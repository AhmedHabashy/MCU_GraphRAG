# MCU_GraphRAG

A knowledge graph of the Marvel screen universe (MCU plus the Fox X-Men, Fantastic Four,
Spider-Man and Sony films) and a GraphRAG question-answering app built on it. The graph answers
multi-hop, timeline, identity/variant and affiliation questions that plain retrieval struggles
with.

- Scope and data sources: [docs/data_sources_and_tiers.md](docs/data_sources_and_tiers.md)
- The graph, node by node: [docs/db_schematics.md](docs/db_schematics.md)
- The RAG design, every decision and its measurements: [docs/rag_design.md](docs/rag_design.md)
- The 50 evaluation questions: [docs/evaluation_questions.md](docs/evaluation_questions.md)

The pipeline: collect data, build merged tables, extract plot facts and write summaries (Claude
Code subagents), load the graph into Neo4j, build the search indexes, then ask questions in the
web app (local, global or DRIFT retrieval, an answer model through OpenRouter).

## Demo

[![Demo of the MCU_GraphRAG web app](docs/demo.gif)](MCU_GraphRAG_demo.mp4)

Click the preview to open the [full video](MCU_GraphRAG_demo.mp4) (33 seconds).

## Setup

```powershell
python -m venv .venv
.venv\Scripts\pip.exe install requests python-dotenv mwparserfromhell neo4j flask pytest
```

Copy `.env.example` to `.env` and fill in a TMDB API key, a Neo4j password of your choice, and,
for retrieval and answers, an OpenRouter key with `EMBEDDING_MODEL` and `QA_MODEL`.

The graph database (Neo4j Community, version pinned in `docker-compose.yml`) runs in Docker:

```powershell
docker compose up -d --wait   # start Neo4j; the graph is kept in the mcu-neo4j-data volume
docker compose down           # stop it (add -v to delete the graph)
```

Neo4j Browser is at http://localhost:7474 (user `neo4j`, the password from `.env`).

## Collecting data

Collected data is written to `source_data/`, which is not committed (see [Data licensing](#data-licensing)).

Collection is incremental: a rerun fetches only titles that are new or whose scope changed
(for example a series gaining a season), and only new credits, people and wiki pages; what
was collected before is kept with its original `retrieved_at`. Each title-based collector
records what it collected in `source_data/collection_scopes/`.

```powershell
.venv\Scripts\python.exe -m src.source_data_collection.build_title_registry   # titles, QIDs, crosswalk IDs
.venv\Scripts\python.exe -m src.source_data_collection.collect_cast           # cast from TMDB, Wikidata, Wikipedia
.venv\Scripts\python.exe -m src.source_data_collection.collect_plots          # plot and episode summaries
.venv\Scripts\python.exe -m src.source_data_collection.collect_characters     # character names, universes, variants
.venv\Scripts\python.exe -m src.source_data_collection.collect_mcu_wiki       # MCU wiki pages: supporting characters, aliases, species
.venv\Scripts\python.exe -m src.source_data_collection.collect_title_details  # directors, writers, first release, sequels
.venv\Scripts\python.exe -m src.source_data_collection.collect_title_stats    # box office, budget, runtime, ratings
.venv\Scripts\python.exe -m src.source_data_collection.collect_phases         # MCU phases (Wikipedia and Wikidata)
.venv\Scripts\python.exe -m src.source_data_collection.collect_teams          # team members (MCU wiki and Marvel Database), team articles
.venv\Scripts\python.exe -m src.source_data_collection.collect_timeline       # in-universe timeline (MCU wiki and Wikipedia)
.venv\Scripts\python.exe -m src.source_data_collection.collect_production     # Wikipedia production / development sections
```

Merged tables built from the collected data are written to `processed_data/` (not committed):

```powershell
.venv\Scripts\python.exe -m src.processing.build_titles                       # first release, release order, phases, sagas, timeline
.venv\Scripts\python.exe -m src.processing.build_characters                   # one character per reality, aliases, variant links
.venv\Scripts\python.exe -m src.processing.build_teams                        # teams and memberships linked to characters
```

## Extracting facts from plots

Facts (who fights, helps, kills or joins whom, with an exact quote as evidence) are extracted
from the plot and episode summaries by Claude Code subagents (Sonnet), following
[src/graph/extraction_prompt.md](src/graph/extraction_prompt.md). Output goes to
`processed_data/extraction/plots/` (not committed).

```powershell
.venv\Scripts\python.exe -m src.graph.prepare_extraction   # chunk inputs; lists pending chunks per agent in batches.json
.venv\Scripts\python.exe -m src.graph.check_extraction     # check every output: known IDs, exact evidence, episodes
```

Each agent gets one batch from `batches.json` (prompt and commands: [docs/extraction_agents.md](docs/extraction_agents.md)): for every chunk it reads `inputs/<chunk>.json`,
writes `outputs/<chunk>.json` and runs the check on it. A chunk is pending only when its output
is missing or older than its input, so a rerun extracts only new or changed text.

## Writing summaries

Summaries of the groupings that have none (characters, teams, series, phases, sagas, universes,
realities) are written and checked by Claude Code subagents (Sonnet), in waves, following
[docs/summary_agents.md](docs/summary_agents.md). Output goes to `processed_data/summaries/`
(not committed).

```powershell
.venv\Scripts\python.exe -m src.graph.summary_inputs    # the input of every summary, from the graph and the tables
.venv\Scripts\python.exe -m src.graph.summary_status    # which summaries are pending, written, checked, kept
.venv\Scripts\python.exe -m src.graph.check_summaries   # check every output against its input
```

## Loading the graph

With Neo4j running (`docker compose up -d --wait`), build the graph in this order. Each run of
`load_neo4j` rebuilds the graph from the tables (about 15 seconds) and clears what the later
steps add, so run them all after it. What every node and relationship means, and where it
comes from: [docs/db_schematics.md](docs/db_schematics.md).

```powershell
.venv\Scripts\python.exe -m src.graph.load_neo4j        # Title, Character, Person, Team, Thing nodes; plot facts as edges
.venv\Scripts\python.exe -m src.graph.profiles          # character profiles
.venv\Scripts\python.exe -m src.graph.load_summaries    # the kept summaries as Summary nodes
.venv\Scripts\python.exe -m src.retrieval.indexes       # passages, keyword and vector indexes (embeddings cached)
.venv\Scripts\python.exe -m pytest -m neo4j             # check the graph, the indexes and the web app on it
.venv\Scripts\python.exe -m src.graph.evaluate          # the 50 evaluation questions on the graph alone
```

## Judging retrieval and answers

Retrieval and answers are judged on the 50 evaluation questions by Claude Code subagents
(Sonnet, two judges per question, the lower verdict counts), not by string matching. Python
runs and times each strategy; the runbook is [docs/retrieval_agents.md](docs/retrieval_agents.md)
and the results are in [docs/rag_design.md](docs/rag_design.md).

```powershell
.venv\Scripts\python.exe -m src.retrieval.evaluation run local       # retrieval only: local, global, drift or aggregate
.venv\Scripts\python.exe -m src.retrieval.evaluation answer local    # with the answer step: local, global or drift
.venv\Scripts\python.exe -m src.retrieval.evaluation carry <run> <previous run>   # reuse judgements where nothing changed
.venv\Scripts\python.exe -m src.retrieval.evaluation report <run>    # verdicts and timings after the judges
```

## Asking questions

With Neo4j running, the graph loaded with its summaries and indexes, and `OPENROUTER_API_KEY`,
`EMBEDDING_MODEL` and `QA_MODEL` in `.env`:

```powershell
.venv\Scripts\python.exe -m src.web.app    # then open http://127.0.0.1:5000
```

Pick the level of detail (local, global or DRIFT), ask, and read the answer with its numbered
citations; the board shows the cards and links the question and the answer name, and the
evidence panel the cited lines. Design: [docs/rag_design.md](docs/rag_design.md), "The front end".

## Tests

```powershell
.venv\Scripts\python.exe -m pytest -m "not validation and not neo4j"   # unit tests (offline)
.venv\Scripts\python.exe -m pytest -m validation                       # checks on collected data (run after collecting)
.venv\Scripts\python.exe -m pytest -m neo4j                            # checks on the running database
```

## Credits

### Data sources

This project is built on openly licensed and publicly documented data. Thanks to
the volunteers and teams who maintain these sources.

| Source | Used for | License / terms | Status |
| --- | --- | --- | --- |
| [Wikidata](https://www.wikidata.org/) | Titles, IDs, cast, characters, dates | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) | In use |
| [Wikipedia](https://en.wikipedia.org/) | Plot summaries, cast sections | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); text from Wikipedia contributors | In use |
| [TMDB](https://www.themoviedb.org/) | Cast and character credits, billing order, ID crosswalk | [TMDB API Terms of Use](https://www.themoviedb.org/api-terms-of-use) | In use |
| [Marvel Database](https://marvel.fandom.com/) (Fandom) | Character names, aliases, reality (Earth designation), affiliations | [CC BY-SA 3.0](https://www.fandom.com/licensing); text from Marvel Database contributors | In use |
| [Marvel Cinematic Universe Wiki](https://marvelcinematicuniverse.fandom.com/) (Fandom) | Supporting characters missing from Wikidata (matched by actor), aliases, species, in-universe timeline, teams | [CC BY-SA 3.0](https://www.fandom.com/licensing); text from MCU Wiki contributors | In use |
| [Comic Vine](https://comicvine.gamespot.com/api/) | Comic storylines and issues (metadata only) | Comic Vine API terms | Not used: comics are out of scope for now |
| [Grand Comics Database](https://www.comics.org/) | Issue-level character appearances | GCD data license | Not used: comics are out of scope for now |

**TMDB notice:** This product uses the TMDB API but is not endorsed or certified by
[TMDB](https://www.themoviedb.org/). The web app shows this notice under the page.

### Models and services

| Service | Used for | Terms |
| --- | --- | --- |
| [OpenRouter](https://openrouter.ai/) | Access to the embedding and answer models | [OpenRouter terms](https://openrouter.ai/terms) |
| OpenAI `text-embedding-3-small` (through OpenRouter) | Embeddings of passages, plot facts, summaries and questions | OpenAI terms of use |
| The answer model in `QA_MODEL` (through OpenRouter) | Writing answers from the retrieved context | The model provider's terms |
| [Anthropic Claude](https://www.anthropic.com/) (Sonnet, as Claude Code subagents) | Extracting plot facts, writing and checking summaries, judging retrieval and answers | Anthropic terms of use |

### Software

| Software | Used for | License |
| --- | --- | --- |
| [Neo4j Community Edition](https://neo4j.com/) | The graph database | GPL v3 |
| [Neo4j Python driver](https://github.com/neo4j/neo4j-python-driver) | Talking to Neo4j | Apache 2.0 |
| [Flask](https://flask.palletsprojects.com/) | The web app's server | BSD 3-Clause |
| [Cytoscape.js](https://js.cytoscape.org/) | The case board's layout, pan and zoom | MIT |
| [Inter](https://rsms.me/inter/) (Google Fonts) | The web app's typeface | SIL Open Font License 1.1 |
| [requests](https://requests.readthedocs.io/), [python-dotenv](https://github.com/theskumar/python-dotenv), [mwparserfromhell](https://github.com/earwig/mwparserfromhell), [pytest](https://pytest.org/) | HTTP, settings, wiki markup, tests | Apache 2.0, BSD 3-Clause, MIT, MIT |

### Built with Claude Code

The code, tests and documentation were written with [Claude Code](https://www.anthropic.com/claude-code)
(Anthropic), working step by step with the author. Claude Code also designed and ran the
workflows that build the knowledge graph: Sonnet subagents extracted the plot facts with their
evidence, wrote and checked every summary, and judged retrieval and answers against the expected
answers, each through the prompts and runbooks in `src/graph/`, `src/retrieval/` and `docs/`.

Marvel characters, titles and related names are trademarks of Marvel / Disney.
This is an independent, non-commercial study project and is not affiliated with
or endorsed by Marvel, Disney, Fox or Sony.

## Data licensing

The code in this repository is MIT licensed (see [LICENSE](LICENSE)). Collected
data keeps the license of its source: Wikipedia text stays CC BY-SA 4.0 and
requires attribution if shared; TMDB data is subject to the TMDB API terms. Every
collected record stores `source`, `source_url`, `retrieved_at` and `license`.
