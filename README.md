# egocentric-context-engine

**The AI context engine for first-person video and audio: what happened, where, when, with evidence.**

Status: early development. The repo holds a 12-week plan and agent instructions. No code exists yet.

## What this project will do

You record first-person video and audio with a phone. Version 1 uses no glasses and no wearable hardware. The research literature calls the person carrying the camera the wearer. This file uses that word. The system then answers questions about the physical world:

- "Where did I last see my multimeter?" The system answers with a place, a time, and a timestamped frame as evidence.
- "How sure are you?" Each answer carries an age and a calibrated confidence value.
- Some questions have no safe answer. The system then refuses and gives a reason code.

Each fact carries two times: when it was true, and when the system recorded it. The literature calls this design bitemporal. The system records corrections as new records. No update overwrites history. All derived state can rebuild from the append-only observation log.

## What this project is not

- Not a glasses app. Version 1 replays recorded files on one workstation.
- Not a person-identification system. No face recognition, and no speaker identification.
- Not a public-space product. The wearer records only in rooms they control.
- Not a finished product. The plan ends with published results at Week 12.

## The research question

Long-term memory systems for first-person video often add a knowledge graph. The project does not assume a graph wins. One question drives the plan: when does a graph beat a state table with hybrid search? Hybrid search queries a keyword index and a vector index together. The project answers with measurements. The measurements use the author's own rooms, objects and questions.

## How version 1 works

The plan defines one pipeline:

1. A replay stage reads recorded files as a stream.
2. A cheap gate drops still or dark segments before any model runs.
3. A redaction stage blurs faces and removes personal text and speech. No unredacted frame reaches storage or a model.
4. A perception model reads selected frames. The model proposes observations. An observation records one event: object, place, relation, time and model confidence.
5. A deterministic reducer writes state from those observations. Only the reducer writes state.
6. The query path reads the state table and the search index. Each answer returns evidence IDs, age and confidence.

## Two assets the plan protects

Open models improve every quarter and raise accuracy for free. The project therefore invests in two assets:

1. The labeled question set for the author's own rooms and objects, plus the harness that scores every claim.
2. The append-only observation log and the deletion path, which the tests check end to end.

## Privacy

- Redaction runs before any storage, log, queue or model call.
- Planted test faces and planted personal sentences check every stored artifact.
- The project reports a measured leak rate. It does not claim complete redaction.
- Deletion covers media, embeddings, crops, indexes and evaluation fixtures. Per-subject encryption keys give the default deletion path.

## Plan summary

- Week 0: dataset access, capture rules, room list, object list.
- Weeks 1 to 3: labeled questions, scoring harness, simple baselines.
- Weeks 4 and 5: edge filtering and redaction.
- Weeks 6 to 8: observation log, state ledger, entity resolution, read-only query service.
- Week 9: the knowledge graph must beat the best baseline without a graph. Otherwise the project drops the graph.
- Weeks 10 to 12: deletion drill, trigger study, published results.

The full plan, with exit criteria, the scorecard and a reading list, lives in [roadmap.md](roadmap.md).

## Repo layout

- [roadmap.md](roadmap.md): the 12-week plan, exit criteria, scorecard and reading list.
- [AGENTS.md](AGENTS.md): instructions for the AI agents that coach the author.
- `docs/adr/` (planned): one short decision record per design choice.
- `goldset/`, `eval/`, `tools/`, `tests/` (planned): created with the code.

## Contributing

No code exists yet. The repo opens to contributions with the Week 12 release.

## License

Apache License 2.0. See [LICENSE](LICENSE).
