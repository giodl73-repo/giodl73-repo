# Gio Della-Libera

I like building things I can poke at. How does a district map change when you
move one boundary? What happens to a fiscal model when you require evidence for
every claimed saving? Can a collection of sources become a paper, a film, or a
game without losing track of where the material came from?

This is where I work through those questions. Some repositories are libraries,
some hold years of notes and experiments, and some have a workbench you can open
in a browser. I use Rust for many of the tools and WebAssembly when it lets a
reader try the same code without installing anything.

[Open the public workbenches](https://giodl73-repo.github.io/NETWORK/) ·
[Try a walkthrough](https://giodl73-repo.github.io/NETWORK/journeys.html)

## How the portfolio fits together

Read the map from the bottom up. The layers describe what the repositories
contribute. A single project can draw from several layers.

| Layer | What it contributes | Repositories |
| --- | --- | --- |
| **Applied and creative work** | Maps, models, papers, films, and games you can explore | NETWORK · TAXLANE · BISECT · OSW · ICELINES · SCHOLAR · REEL · RULEYARD |
| **Research methods and verification** | Ways to test ideas, review decisions, and replay what happened | CHARTER · LATTICE · RADIX |
| **Reusable libraries and tools** | Graph algorithms, document workflows, and tools for fetching and tracking assets | GRAPH · METIS-CORE · MDKIT · FLETCH · TIG |
| **Sources and knowledge** | Historical sources, stable identities, and reference material | ANNALS · CANON · MAXIM |

## Sources and knowledge

I want to be able to revisit a source and understand why it was used. These
projects approach that from three different directions: history, identity, and
reference writing.

- **ANNALS** is where I work on the history of people, institutions, and
  language. FONTES records source authority and reuse decisions. LUCIA,
  DUCHY, and LEXIS explore historical lives, institutions, and language.
  [ANNALS](https://github.com/giodl73-repo/ANNALS)
- **CANON** explores how records about the same subject stay connected as
  names, sources, and versions change. FAUNA and FLORA are concrete examples
  within its six domain catalogs. [CANON](https://github.com/giodl73-repo/CANON)
- **MAXIM** is the reference library. It is a place to start reading about a
  topic and follow the references into more detail.
  [MAXIM](https://github.com/giodl73-repo/MAXIM)

## Reusable libraries and tools

Several projects need the same basics: fetch a source, point to the relevant
part of a document, work with a graph, or tell which version of an asset was used.

- **MDKIT** brings together document addressing, selection, validation, and
  transfer. Try `mdkit build` to turn a Markdown guide into HTML with PROOF,
  or browse MDPATH for document references and MDPORT for portable bundles.
  [MDKIT](https://github.com/giodl73-repo/MDKIT)
- **GRAPH** collects graph and district-plan tools. Its projects cover graph
  data, district-plan analysis, and counting and audit libraries.
  **METIS-CORE** is the Rust implementation of METIS graph partitioning.
  [GRAPH](https://github.com/giodl73-repo/GRAPH) ·
  [METIS-CORE](https://github.com/giodl73-repo/METIS-CORE)
- **FLETCH** handles fetching and caching source material. **TIG** tracks how
  assets relate to one another and how they change over time, using Git and
  git-annex. [FLETCH](https://github.com/giodl73-repo/FLETCH) ·
  [TIG](https://github.com/giodl73-repo/TIG)

## Research methods and verification

I want a reviewer to see the assumptions, rerun a case, or trace a decision
back to the evidence that prompted it.

- **CHARTER** brings together reusable practices for work agreements,
  review, guides, and verification. Start with ROLES for review ownership,
  GUIDE for task walkthroughs, or SCENARIUM for repeatable scenarios.
  [CHARTER](https://github.com/giodl73-repo/CHARTER)
- **LATTICE** explores how to assemble and inspect the context an AI system
  uses. Its WITNESS project records and replays how a harness used that
  context. [LATTICE](https://github.com/giodl73-repo/LATTICE)
- **RADIX** is my lab for mathematics, experimental computing, and
  computational physics. It brings together projects including ROOT,
  SQUAREBIT, and MISER. [RADIX](https://github.com/giodl73-repo/RADIX)

## Applied and creative work

This is where the abstractions meet a subject. Sometimes the result is a
model you can interrogate. Sometimes it is a workflow for making something.

- **NETWORK** looks at how infrastructure and territory fit together across
  transport, communications, water, and utilities. ROUTE, PACKET, and TERRAIN
  offer different ways into that work. **TAXLANE** examines public spending,
  payment integrity, and tax design, with explicit evidence requirements for
  claims about savings. [NETWORK](https://github.com/giodl73-repo/NETWORK) ·
  [TAXLANE](https://github.com/giodl73-repo/TAXLANE)
- **BISECT** explores redistricting algorithms. **OSW**, Ocean States of the
  World, maps ocean provinces alongside waters, currents, fronts, and depth
  layers. **ICELINES** studies NHL rosters and performance through depth
  charts, rankings, and trade analysis. [BISECT](https://github.com/giodl73-repo/BISECT) ·
  [OSW](https://github.com/giodl73-repo/OSW) ·
  [ICELINES](https://github.com/giodl73-repo/ICELINES)
- **SCHOLAR** supports the full life of a research paper, from drafting and
  review through revision and submission.
  [SCHOLAR](https://github.com/giodl73-repo/SCHOLAR)
- **REEL** is the film and video lab. SCENE and SCORE are entry points into
  how a production comes together. **RULEYARD** is where I explore game
  rules and playable experiments such as CERES, HUNT, and TIGRIS.
  [REEL](https://github.com/giodl73-repo/REEL) ·
  [RULEYARD](https://github.com/giodl73-repo/RULEYARD)

If a repository contains several named projects, its project index is the best
place to find their source, guides, and workbenches. The
[project-hosting standard](docs/project-hosting-standard.md) explains how those
pieces are organized. The [walkthroughs](https://giodl73-repo.github.io/NETWORK/journeys.html)
show how to package a document, carry a LATTICE result into WITNESS, or review a
REEL assembly. OCTAVO coordinates the separate media repositories.

## Reach me

- **Email:** giodl73@gmail.com
- **GitHub:** [@giodl73-repo](https://github.com/giodl73-repo)

## License

Original software uses MIT. Original non-software content uses CC BY-NC 4.0.
Third-party material retains its own terms. See [LICENSE](LICENSE).
