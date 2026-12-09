# Gio Della-Libera

I build research tools, simulations, and creative systems. They share a practical
pattern: record where the evidence came from, turn it into a model or artifact,
and make the result inspectable. Rust powers many of the libraries, command-line
tools, and WebAssembly workbenches.

[Explore the public workbenches](https://giodl73-repo.github.io/NETWORK/), read
[MAXIM](https://github.com/giodl73-repo/MAXIM), or start with the repositories below.

## The public portfolio

### Portfolio layers

Read from the bottom up, from source material through reusable tools and methods
to applied modeling, scholarly writing, media production, and games. The
layers group work by purpose. Project hosts appear at every layer.

```mermaid
flowchart BT
    sources["<b>Sources and knowledge</b><br/>ANNALS · CANON · MAXIM"]
    tools["<b>Reusable libraries and tools</b><br/>FLETCH · GRAPH · MDVIEW · METIS-CORE · TIG"]
    methods["<b>Research methods and verification</b><br/>CHARTER · LATTICE · RADIX"]
    outputs["<b>Applied and creative work</b><br/>Project hosts · NETWORK · TAXLANE · REEL · RULEYARD<br/>Focused repos · BISECT · ICELINES · OSW · SCHOLAR"]
    sources ~~~ tools ~~~ methods ~~~ outputs
    classDef source fill:#184451,stroke:#6fb4c1,color:#fff
    classDef tool fill:#25466b,stroke:#85b7ea,color:#fff
    classDef method fill:#483d70,stroke:#beafea,color:#fff
    classDef output fill:#623758,stroke:#e6a9cd,color:#fff
    class sources source
    class tools tool
    class methods method
    class outputs output
```

### Explore the project hosts

A project host owns a catalog of named projects. Start at the host for the
project index, build instructions, and source. The shared launcher opens public
workbenches and source-only quickstarts.

| Project hosts | What you can find inside |
| --- | --- |
| [ANNALS](https://github.com/giodl73-repo/ANNALS) and [CANON](https://github.com/giodl73-repo/CANON) | Historical sources and canonical records, including FONTES in ANNALS and FLORA in CANON |
| [GRAPH](https://github.com/giodl73-repo/GRAPH) and [MDVIEW](https://github.com/giodl73-repo/MDVIEW) | Graph and district-plan tools such as RLINE, and document tools such as MDPATH and MDPORT |
| [CHARTER](https://github.com/giodl73-repo/CHARTER), [LATTICE](https://github.com/giodl73-repo/LATTICE), and [RADIX](https://github.com/giodl73-repo/RADIX) | Decision and review methods, context replay, and research in math and computing |
| [NETWORK](https://github.com/giodl73-repo/NETWORK) and [TAXLANE](https://github.com/giodl73-repo/TAXLANE) | Infrastructure and territory projects such as ROUTE and TERRAIN, and fiscal modeling projects such as ANCHOR and LIFELINE |
| [REEL](https://github.com/giodl73-repo/REEL) and [RULEYARD](https://github.com/giodl73-repo/RULEYARD) | Media production projects such as SCENE and SCORE, and games and playable experiments such as CERES |

[Browse the workbenches](https://giodl73-repo.github.io/NETWORK/) · [Follow a project walkthrough](https://giodl73-repo.github.io/NETWORK/journeys.html)

### Repository guide

| Area | Repositories |
| --- | --- |
| Sources and knowledge | [ANNALS](https://github.com/giodl73-repo/ANNALS) hosts historical research and source custody, including FONTES and RUINS. [MAXIM](https://github.com/giodl73-repo/MAXIM) publishes reference guides. [FLETCH](https://github.com/giodl73-repo/FLETCH) handles acquisition and caching. [CANON](https://github.com/giodl73-repo/CANON) brings identity and six domain catalogs together. |
| Documents, context, and verification | [MDVIEW](https://github.com/giodl73-repo/MDVIEW) selects, validates, and packages documents. [LATTICE](https://github.com/giodl73-repo/LATTICE) makes AI context and replay auditable. [CHARTER](https://github.com/giodl73-repo/CHARTER) houses decision and review methods, including ROLES, SIGNALS, and STACK-AND-TRACK. |
| Algorithms and research | [GRAPH](https://github.com/giodl73-repo/GRAPH) provides graph and district-plan libraries. [METIS-CORE](https://github.com/giodl73-repo/METIS-CORE) implements graph partitioning in Rust. [RADIX](https://github.com/giodl73-repo/RADIX) houses math, computing, and physics research. |
| Applied modeling | [NETWORK](https://github.com/giodl73-repo/NETWORK) covers infrastructure and territory planning. [TAXLANE](https://github.com/giodl73-repo/TAXLANE) models public finance. [BISECT](https://github.com/giodl73-repo/BISECT) studies redistricting. [OSW](https://github.com/giodl73-repo/OSW) maps ocean systems. [ICELINES](https://github.com/giodl73-repo/ICELINES) analyzes NHL rosters and performance. |
| Scholarly writing | [SCHOLAR](https://github.com/giodl73-repo/SCHOLAR) supports the full paper workflow from drafting through review, revision, and submission. |
| Creative production and games | [REEL](https://github.com/giodl73-repo/REEL) builds media production workflows. [RULEYARD](https://github.com/giodl73-repo/RULEYARD) houses games and playable experiments. [TIG](https://github.com/giodl73-repo/TIG) manages asset relationships, versions, and lifecycle. |

## How the pieces connect

[FONTES in ANNALS](https://github.com/giodl73-repo/ANNALS/tree/main/projects/fontes)
records source authority, permissions, and reuse decisions. MDVIEW can address
and package documentary evidence. GRAPH supplies graph kernels to MDVIEW and
supports territory analysis in NETWORK. LATTICE’s
[WITNESS project](https://github.com/giodl73-repo/LATTICE/tree/main/projects/witness)
records and replays how a harness used context. CHARTER’s
[ROLES project](https://github.com/giodl73-repo/CHARTER/tree/main/projects/roles)
provides the repository-local review convention.

Project hosts link to their catalogs from the root README. The shared launcher
links to browser workbenches and source-only quickstarts. Follow the
[project workflows](https://giodl73-repo.github.io/NETWORK/journeys.html) to
package a document, carry a LATTICE result into WITNESS, or review a REEL assembly.
The [project-hosting standard](docs/project-hosting-standard.md) describes how
these repositories organize projects, evidence, and releases.

## Media coordination

OCTAVO tracks eight media repositories. Each repository owns its own work and
releases.

## Reach me

- **Email:** giodl73@gmail.com
- **GitHub:** [@giodl73-repo](https://github.com/giodl73-repo)

## License

Original software uses MIT. Original non-software content uses CC BY-NC 4.0.
Third-party material retains its own terms. See [LICENSE](LICENSE).
