# Gio Della-Libera

I like building things I can poke at. Move a boundary on a district map and see what changes. Ask a budget model where a claimed saving came from. Open a game, replay a turn, and see whether the rules account for what just happened. I come back to the same question in all of these projects. How much of the work can I put in the reader's hands?

The repositories here span historical research, mathematics, public finance, infrastructure, scholarly writing, film, and games. The variety is part of the appeal. A question I meet while editing a source collection can come back in a different form when I try to explain a simulation. In both cases someone needs to know what went in, what changed, and enough about the process to follow it for themselves.

I use Rust for many of the libraries and command-line tools. When a project makes sense as a browser workbench, WebAssembly can bring the same implementation to a reader who just wants to try a case. Some projects are best approached through the source or the paper. Others make more sense once you have changed an input and seen a result. [Open the public workbenches](https://giodl73-repo.github.io/NETWORK/) or [try a walkthrough](https://giodl73-repo.github.io/NETWORK/journeys.html).

## How the portfolio fits together

The map starts with the work you can explore: models, maps, papers, films, and games. Below that are the methods I use to test ideas, the tools that support more than one project, and the sources those projects draw on. The sections follow that same order.

| Layer | What it contributes | Repositories |
| --- | --- | --- |
| **Applied and creative work** | Maps, models, papers, films, and games you can explore | NETWORK · TAXLANE · BISECT · OSW · ICELINES · SCHOLAR · REEL · RULEYARD |
| **Research methods and verification** | Ways to test ideas, review decisions, and replay what happened | CHARTER · LATTICE · RADIX |
| **Reusable libraries and tools** | Graph algorithms, document workflows, and tools for fetching and tracking assets | GRAPH · METIS-CORE · MDKIT · FLETCH · TIG |
| **Sources and knowledge** | Historical sources, stable identities, and reference material | ANNALS · CANON · MAXIM |

The map shows what the repositories contribute. A paper can use several layers at once. It might draw on material whose provenance is recorded in ANNALS, use a document tool to identify a passage, and rely on a CHARTER scenario to explain what a model did. A game might start as an experiment in RULEYARD and uncover a need for a better way to represent a replay. Those are ways to navigate the work. Each repository explains which parts it actually uses.

## Applied and creative work

The rest of the portfolio is where I take those habits into particular subjects. A transport network brings different constraints from a tax model, and a board-game turn has a different kind of consequence from a decision in a paper. Those differences are what make this worth doing. I want the tool to make the details easier to see while leaving the subject recognizable to someone who already knows it.

### Infrastructure, territory, and public money

NETWORK is about how people and places connect to services. A change in a corridor can alter what is reachable. A disruption can expose which links a system depends on. Whether the subject is transportation, communications, water, or another utility, I want to be able to describe the baseline, change one condition, and see what the project says that change affects. ROUTE, PACKET, and TERRAIN give different ways into that work. They have their own models and can share the vocabulary for describing a scenario. [Explore NETWORK](https://github.com/giodl73-repo/NETWORK).

TAXLANE takes a similar interest in assumptions into public finance. If a proposal describes a saving, where does the figure come from? Does another proposal count the same amount? What would it take to implement the change, and what might it do to the service being paid for? The research works through evidence for spending and payment claims before using them in a fiscal scenario. The browser budget explorer is a practical place to start. You can adjust hypothetical receipts and spending, then see how those assumptions affect the financing gap. [Explore TAXLANE](https://github.com/giodl73-repo/TAXLANE) or [try the budget explorer](https://giodl73-repo.github.io/TAXLANE/).

### Maps, boundaries, and teams

BISECT asks what it would look like for a legislature or redistricting commission to draw districts in a way that staff, lawmakers, and the public could retrace. Start with Census geography and population, choose a chamber and district count, and generate a candidate map. The method treats neighboring Census units as a graph and divides it repeatedly, balancing population as it goes and considering the length of the boundaries it cuts.

That gives a legislative staffer a concrete map to bring into a discussion. Where did the lines fall? How closely do district populations match? Which counties were split? Could a reviewer rerun the same setup and trace the result back to its inputs? BISECT brings map generation, analysis, reporting, and recorded evidence into one research workflow. The maps can inform deliberation, while the legislature or commission retains responsibility for its criteria, public process, and final decision. [Explore BISECT](https://github.com/giodl73-repo/BISECT) or [follow the Vermont example](https://github.com/giodl73-repo/BISECT/tree/main/examples/vermont-2020-walkthrough).

Ocean States of the World, or OSW, starts from a different kind of map. Ocean provinces can give a reader an initial orientation. Waters, currents, fronts, and depth layers add relationships that cross or sit beneath those outlines. The atlas is a way to explore several geographies of the same water at once. [Explore OSW](https://github.com/giodl73-repo/OSW).

ICELINES brings quantitative questions into hockey. Depth charts are about how a roster fits together. Pace-adjusted rankings and trade analysis offer other views of how players and teams are doing. An interesting comparison can start with the same group of players and turn on which question you ask about them. [Explore ICELINES](https://github.com/giodl73-repo/ICELINES).

### Making papers, films, and games

SCHOLAR covers the life of a research paper. Getting an initial draft down is one part of the work. The paper also has to survive review, absorb revisions, retain the sources behind its claims, and reach submission in a form someone else can read. I think of it as a workshop for the manuscript across those stages, with room for the review and revision that make the argument clearer. [Explore SCHOLAR](https://github.com/giodl73-repo/SCHOLAR).

REEL is my film and video lab. A scene can start as text, acquire a score, and eventually take its place in an assembly that someone needs to review. SCENE and SCORE are ways into that work. The production questions are familiar if you have ever returned to an edit later and tried to work out which material it used or why a choice was made. I want the tools to help with those questions while leaving space for the creative decisions. OCTAVO coordinates the separate media repositories. [Explore REEL](https://github.com/giodl73-repo/REEL).

RULEYARD is where I work on games and playable experiments. I enjoy the point where a written rule becomes something you can actually try and discover where your explanation was incomplete. AMAZE works with escape rooms, clues, and locks. TIGRIS explores board games, scenarios, and turns. Other projects such as CERES and HUNT give the collection more places to test how a ruleset is presented and how play is recorded. Each game keeps its own rules and release decisions. Shared tools help capture what happened so a player or reviewer can revisit it. [Explore RULEYARD](https://github.com/giodl73-repo/RULEYARD).

## Research methods and verification

A result often looks cleaner than the process that produced it. By the time a demo is ready, the false starts, judgment calls, and awkward boundary cases are easy to forget. I want the finished work to leave a trail that a reviewer can use. The review should expose enough of the method that someone can challenge a particular assumption or rerun a case without first reconstructing the whole project.

CHARTER collects practices that apply across repositories. ROLES makes it explicit who looks at which part of the work. GUIDE is concerned with whether a reader can do something and recover when a step fails. SCENARIUM gives repeatable scenarios a home, while SIGNALS and PACT address decisions and working agreements. I use the project-hosting conventions to keep build instructions, evidence, and ownership close to the work they govern. [Explore CHARTER](https://github.com/giodl73-repo/CHARTER) or read the [project-hosting standard](docs/project-hosting-standard.md).

LATTICE asks a related question about AI systems. If a tool saw some parts of a collection and left other parts out, can you reconstruct the selection? That matters when two runs come to different conclusions. You want to know what each run could see, how its context was assembled, and what changed between runs. LATTICE provides primitives for selecting and explaining context. WITNESS records and replays how a harness used it, giving a reviewer a concrete run to inspect. [Explore LATTICE](https://github.com/giodl73-repo/LATTICE).

RADIX is the place I give mathematical and computational experiments room to develop. ROOT, SQUAREBIT, OXIGEN, MISER, and CONTOUR sit together because I often want to compare how a question is represented, what an implementation can compute, and what the result gives me reason to believe. These projects range across mathematics, experimental computing, and computational physics. Their own guides explain which experiments are ready to run and how to interpret what comes out. [Explore RADIX](https://github.com/giodl73-repo/RADIX).

## Reusable libraries and tools

I tend to notice the same operations resurfacing across projects. I need to fetch something and know which copy I used. I want to point to a single part of a document. Another project needs to represent a set of connected places, or explain how a graph was divided. When those jobs recur, I give the common operation a library or a tool that can be understood on its own.

### Working with documents and assets

MDKIT is the entry point for my document tools. If you have a Markdown guide and want to see what a reader will get, `mdkit build guide.source.md` uses PROOF to produce HTML and report the output path. That is a small workflow with a useful property: after a failed build, the previous working file is still available and the failure is visible at the command line.

The suite also gives the other document jobs a home. MDPATH deals with addressing a place in a document. MDCROP selects a portion of a document or corpus. MDPORT packages document context for transfer, and SLICE handles queries over structured records and artifact views. The interesting question is what survives a handoff. When you take an excerpt into another tool, can the next person still identify where it came from and what was selected? [Explore MDKIT](https://github.com/giodl73-repo/MDKIT).

FLETCH and TIG operate at different points in that story. FLETCH handles acquisition and caching, so repeated work can start from a known copy. TIG follows assets as they are related, revised, and used over time, with Git and git-annex underneath. Think of a film assembly whose inputs have changed since the first cut. The question then is which source and revision go with the cut you are looking at. [Explore FLETCH](https://github.com/giodl73-repo/FLETCH) and [TIG](https://github.com/giodl73-repo/TIG).

### Working with graphs

Once you turn a collection of places or objects into a graph, connections become something you can inspect and compute with. GRAPH is where I collect that reusable work. RLINE, RPLAN, and RCOUNT cover graph tooling, district-plan packages, and election count and audit work. An algorithmic change belongs in a library with its own evidence. A claim about an actual plan still has to account for the data and the rules of that problem.

METIS-CORE tackles the narrower job of graph partitioning in Rust. Partitioning gives you a way to divide a large graph into pieces while taking the connections between them into account. It is an example of the kind of operation I want to be able to discuss and test independently of any particular map. [Explore GRAPH](https://github.com/giodl73-repo/GRAPH) and [METIS-CORE](https://github.com/giodl73-repo/METIS-CORE).

## Sources and knowledge

A source earns its place in a project through the claim it supports. A citation may take a reader back to a document, but a project also needs to explain which version mattered and what the author took from it. A name can refer to different people in different records. The same person or place can appear under several names. Two apparently conflicting accounts might be describing different dates. I find these distinctions endlessly productive because they change what the evidence allows you to say.

### Following the record

ANNALS is where I explore the histories of people, institutions, and language. LUCIA, DUCHY, and LEXIS make it possible to enter that work through different subjects. FONTES deals with the source itself, including authority, permissions, and reuse decisions. That matters when a source starts in a research note and later becomes part of a dataset, a publication, or some other artifact. A reader needs a way back to the original, and an editor needs to know what can travel with the material. [Explore ANNALS](https://github.com/giodl73-repo/ANNALS).

CANON takes up the identity problem. Imagine finding a subject in two records with different names, or seeing the same name used decades apart. To connect the records responsibly, you need a source-backed reason to believe they concern the same entity and a way to represent what changed over time. CANON holds that identity and continuity work at the root. Domain projects such as FAUNA and FLORA own the records and examples that give the problem a concrete shape. The browser workbenches give you a place to see how those records are presented. [Explore CANON](https://github.com/giodl73-repo/CANON) or [open its workbenches](https://giodl73-repo.github.io/CANON/).

MAXIM is a place to read. The reference material lets me gather an explanation around a subject and give readers somewhere sensible to go next. I think of it as the shelf I wish I had when opening an unfamiliar topic. A good entry gives you the words to ask a better question, then sends you toward sources that can deepen the answer. [Read MAXIM](https://github.com/giodl73-repo/MAXIM).

## A way to read across the layers

Take a question about the effect of a change in access. Start with the baseline and ask where its boundaries or network data came from. Then ask the project to describe the change in terms you could apply a second time. A graph library can help compute something about the new state. A scenario record can help explain what was held fixed. The result can go into prose with enough detail for a reader to decide whether the comparison matches the original question.

That same reading habit works with a small creative example. Start with a scene in an assembly or a move in a saved game. Work backward to the source and the version that informed it. Then run the relevant part again if the project exposes it. Sometimes the useful discovery is a detail that was never recorded, such as which source supplied a line of text or which rule decided a tie. Those are concrete gaps to fix the next time around.

## Where to start

If you want to try something right away, pick a workbench and change one input that you understand. If you prefer a worked example, the walkthroughs show how to package a document, carry a LATTICE result into WITNESS, or review a REEL assembly. The project catalog in each host repository points to its source and guides when you want to see the details. [Browse the workbenches](https://giodl73-repo.github.io/NETWORK/) or [follow a walkthrough](https://giodl73-repo.github.io/NETWORK/journeys.html).

## Reach me

You can reach me at [giodl73@gmail.com](mailto:giodl73@gmail.com) or find me on GitHub as [@giodl73-repo](https://github.com/giodl73-repo).

## License

Original software uses MIT. Original non-software content uses CC BY-NC 4.0. Third-party material retains its own terms. See [LICENSE](LICENSE).
