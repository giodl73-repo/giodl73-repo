# Gio Della-Libera

I like building things I can poke at. Move a boundary on a district map and see what changes. Ask a budget model where a claimed saving came from. Open a game, replay a turn, and see whether the rules account for what just happened. I come back to the same question in all of these projects. How much of the work can I put in the reader's hands?

The repositories here span historical research, mathematics, public finance, infrastructure, scholarly writing, film, and games. The variety is part of the appeal. A question I meet while editing a source collection can come back in a different form when I try to explain a simulation. In both cases someone needs to know what went in, what changed, and enough about the process to follow it for themselves.

I use Rust for many of the libraries and command-line tools. When a project makes sense as a browser workbench, WebAssembly can bring the same implementation to a reader who just wants to try a case. Some projects are best approached through the source or the paper. Others make more sense once you have changed an input and seen a result. [Open the public workbenches](https://giodl73-repo.github.io/NETWORK/) or [try a walkthrough](https://giodl73-repo.github.io/NETWORK/journeys.html).

<a href="https://github.com/giodl73-repo/NETWORK/tree/main/projects/route"><img src="https://raw.githubusercontent.com/giodl73-repo/NETWORK/2c02e8e769f581bbfa25faa18681d620de1811e4/projects/route/maps/beck-schematic.png" alt="Continental Metro from ROUTE, with colored lines for major U.S. Interstate freight corridors and circles for transfer hubs" width="880"></a>

*The Continental Metro from ROUTE draws major U.S. Interstate freight corridors like a subway map. Select the map to explore the Interstate 2.0 project.*

## How the portfolio fits together

The map starts with the work you can explore: models, maps, papers, films, and games. Below that are the methods I use to test ideas, the tools that support more than one project, and the sources those projects draw on. The sections follow that same order.

| Layer | What it contributes | Repositories |
| --- | --- | --- |
| **Applied and creative work** | Maps, models, papers, films, and games you can explore | NETWORK · TAXLANE · BISECT · OCEANIA · [CADENCE](#sky-ocean-and-earth-history) · ICELINES · SCHOLAR · REEL · RULEYARD |
| **Research methods and verification** | Ways to test ideas, review decisions, and replay what happened | [CONTACT](https://github.com/giodl73-repo/CONTACT) · CHARTER · LATTICE · RADIX · [TENSOR](https://giodl73-repo.github.io/TENSOR/) |
| **Reusable libraries and tools** | Graph algorithms, document workflows, and tools for fetching and tracking assets | GRAPH · METIS-CORE · MDKIT · FLETCH · TIG |
| **Sources and knowledge** | Historical sources, stable identities, and reference material | ANNALS · CANON · MAXIM · LEXICON · DEWEY |

The map shows what the repositories contribute. A paper can use several layers at once. It might draw on material whose provenance is recorded in ANNALS, use a document tool to identify a passage, and rely on a CHARTER scenario to explain what a model did. A game might start as an experiment in RULEYARD and uncover a need for a better way to represent a replay. Those are ways to navigate the work. Each repository explains which parts it actually uses.

## Applied and creative work

The rest of the portfolio is where I take those habits into particular subjects. A transport network brings different constraints from a tax model, and a board-game turn has a different kind of consequence from a decision in a paper. Those differences are what make this worth doing. I want the tool to make the details easier to see while leaving the subject recognizable to someone who already knows it.

### Infrastructure, territory, and public money

NETWORK is about how people and places connect to services. A change in a corridor can alter what is reachable. A disruption can expose which links a system depends on. Whether the subject is transportation, communications, water, or another utility, I want to be able to describe the baseline, change one condition, and see what the project says that change affects. ROUTE, PACKET, and TERRAIN give different ways into that work. They have their own models and can share the vocabulary for describing a scenario. ROUTE offers a concrete place to start. Its Interstate 2.0 project asks what a next-generation national road system should promise and gives planners a worked research path into that question. [Explore NETWORK](https://github.com/giodl73-repo/NETWORK) or [change demand in ROUTE](https://giodl73-repo.github.io/NETWORK/workbenches/route/).

TAXLANE takes a similar interest in assumptions into public finance. If a proposal describes a saving, where does the figure come from? Does another proposal count the same amount? What would it take to implement the change, and what might it do to the service being paid for? The research works through evidence for spending and payment claims before using them in a fiscal scenario. The browser budget explorer is a practical place to start. You can adjust hypothetical receipts and spending, then see how those assumptions affect the financing gap. [Explore TAXLANE](https://github.com/giodl73-repo/TAXLANE) or [try the budget explorer](https://giodl73-repo.github.io/TAXLANE/).

<a href="https://giodl73-repo.github.io/TAXLANE/?scenario=%7B%22lane_change_bps%22%3A%7B%22health%22%3A-1000%7D%2C%22receipts_change_bps%22%3A0%2C%22transit_share_bps%22%3A0%2C%22transit_area%22%3A0%7D"><img src="https://raw.githubusercontent.com/giodl73-repo/TAXLANE/026e4223da5de6408e14d63f17860af864260b31/docs/images/budget-explorer-scorecard.png" alt="TAXLANE budget scorecard showing a hypothetical 10 percent reduction in non-Medicare health funding" width="440"></a>

*Try a hypothetical funding change in TAXLANE and see how it affects the financing gap against the FY2025 baseline.*

### Maps, boundaries, and teams

BISECT asks what it would look like for a legislature or redistricting commission to draw districts in a way that staff, lawmakers, and the public could retrace. Start with Census geography and population, choose a chamber and district count, and generate a candidate map. The method treats neighboring Census units as a graph and divides it repeatedly, balancing population as it goes and considering the length of the boundaries it cuts.

That gives a legislative staffer a concrete map to bring into a discussion. Where did the lines fall? How closely do district populations match? Which counties were split? Could a reviewer rerun the same setup and trace the result back to its inputs? BISECT brings map generation, analysis, reporting, and recorded evidence into one research workflow. The maps can inform deliberation, while the legislature or commission retains responsibility for its criteria, public process, and final decision. [Explore BISECT](https://github.com/giodl73-repo/BISECT) or [follow the Vermont example](https://github.com/giodl73-repo/BISECT/tree/main/examples/vermont-2020-walkthrough).

<a href="https://github.com/giodl73-repo/BISECT"><img src="https://raw.githubusercontent.com/giodl73-repo/BISECT/ec4332ee20e4bb3eab6393aac44e22d5b128c5f2/docs/figures/minnesota_round_3.png" alt="BISECT research map of Minnesota after three rounds of splitting, with eight numbered regions" width="420"></a>

*BISECT shows how earlier splits shape the eight regions in this Minnesota research example.*

OCEANIA is my attempt to give the ocean the kind of atlas we take for granted on land, while showing how much harder it is to map a place that moves. Most of us can name the continents and follow their borders. Ask what lies beneath the water off the same coast, which current connects it to a distant region, or where an unusual heat event is unfolding, and that familiar map runs out quickly.

What makes OCEANIA worth opening is the combination. The atlas gives you provinces and depth layers to orient yourself. The motion almanac lets you follow currents and eddies across those regions. The event views add temperature and heat, with sources and dates so you can see which observations support the picture. Start with a coast you know, then see how many different geographies occupy the water beside it. [Explore the atlas](https://giodl73-repo.github.io/OCEANIA/atlas/), [follow the currents](https://giodl73-repo.github.io/OCEANIA/almanac/), or [look at ocean heat and events](https://giodl73-repo.github.io/OCEANIA/event/). [Browse OCEANIA source and methods](https://github.com/giodl73-repo/OCEANIA).

ICELINES is for the hockey question that takes you from tonight's lineup to a season twenty years ago. The application ships with 38 NHL seasons, from 1987–88 through 2025–26, excluding the 2004–05 lockout. That history is available offline. You can look up a player's career, compare Gretzky and Lemieux across seasons, or see how a team's depth and player deployment fit together.

RINKCRAFT adds a closer look at player profiles. Pick a skater or goalie and a span of seasons to see how the numbers changed, with source information and missing statistics carried through. The Rink brings the other views into a hockey-shaped tour, from league and team views to offense, defense, goaltending, fantasy decisions, and what-if forecasts. [Tour ICELINES](https://giodl73-repo.github.io/ICELINES/), [try a historical comparison](https://github.com/giodl73-repo/ICELINES/blob/master/docs/guides/05-comps-history.md), or [read how RINKCRAFT profiles work](https://github.com/giodl73-repo/ICELINES/blob/master/design/specs/rinkcraft-stat-profile.md).

<a href="https://rinkcraft-nhl-preview.ivoryorchid34.chatgpt.site/?player=8477492&amp;season=20242025&amp;theme=ice"><img src="assets/rinkcraft-mackinnon-2024-25.png" alt="Nathan MacKinnon’s RINKCRAFT card for the 2024–25 season, showing his playing tendencies, skating speed, scoring rates, and deployment" width="680"></a>

*Open Nathan MacKinnon’s 2024–25 RINKCRAFT card to inspect his scoring, skating speed, and usage, or switch seasons to see what changed.*

### Sky, ocean, and Earth history

CADENCE is an interactive research atlas for cycles in the sky and oceans and their timing against Earth history. It brings together Earth’s precessions and ice-age records, seasonal ocean currents, and the changing shapes of familiar star patterns. Its Rust-powered browser tools let a reader ask when several events last lined up and see how that answer changes with the model or timing tolerance. [Open the CADENCE atlas](https://giodl73-repo.github.io/CADENCE/), [try an overlap search](https://giodl73-repo.github.io/CADENCE/overlap.html), or [browse the source and methods](https://github.com/giodl73-repo/CADENCE).

### Making papers, films, and games

Open SCHOLAR when you have an argument worth writing down and want a way to carry it all the way to submission. A manuscript changes as reviewers question a claim, ask for another experiment, or find a gap in the explanation. SCHOLAR puts drafting, review, revision, and submission in the same workflow. Its scope is the paper as a piece of work that has to hold up across several rounds of scrutiny. [Explore SCHOLAR](https://github.com/giodl73-repo/SCHOLAR).

REEL is my film and video lab. If you want to see how a project fits together before a final render, open the assembly workbench. It lets you inspect the relationships inside an assembly and see what depends on what. The individual projects follow different parts of making the film, from prose and scenes to scoring and performance. The interesting thread is the passage from an idea on the page to a production someone else can inspect and revise. OCTAVO coordinates the separate media repositories. [Open the REEL assembly workbench](https://giodl73-repo.github.io/REEL/assembly/) or [browse its projects](https://github.com/giodl73-repo/REEL).

RULEYARD is where I work on games and playable experiments. I enjoy the point where a written rule becomes something you can actually try and discover where your explanation was incomplete. AMAZE works with escape rooms, clues, and locks. TIGRIS explores board games, scenarios, and turns. Other projects such as CERES and HUNT give the collection more places to test how a ruleset is presented and how play is recorded. Each game keeps its own rules and release decisions. Shared tools help capture what happened so a player or reviewer can revisit it. [Explore RULEYARD](https://github.com/giodl73-repo/RULEYARD).

## Research methods and verification

CONTACT is the Contact Studies research library. It asks why contact can lead to cooperation or conflict and how to tell what the evidence supports. Browse 117 modules, follow a claim to its source, or search inside the readings with Rust and WebAssembly. [Open Contact Studies](https://giodl73-repo.github.io/CONTACT/) · [Browse the repo](https://github.com/giodl73-repo/CONTACT).

A result often looks cleaner than the process that produced it. By the time a demo is ready, the false starts, judgment calls, and awkward boundary cases are easy to forget. I want the finished work to leave a trail that a reviewer can use. The review should expose enough of the method that someone can challenge a particular assumption or rerun a case without first reconstructing the whole project.

CHARTER collects practices that apply across repositories. ROLES makes it explicit who looks at which part of the work. GUIDE is concerned with whether a reader can do something and recover when a step fails. SCENARIUM gives repeatable scenarios a home, while SIGNALS and PACT address decisions and working agreements. I use the project-hosting conventions to keep build instructions, evidence, and ownership close to the work they govern. [Explore CHARTER](https://github.com/giodl73-repo/CHARTER) or read the [project-hosting standard](docs/project-hosting-standard.md).

LATTICE asks a related question about AI systems. If a tool saw some parts of a collection and left other parts out, can you reconstruct the selection? That matters when two runs come to different conclusions. You want to know what each run could see, how its context was assembled, and what changed between runs. LATTICE provides primitives for selecting and explaining context. WITNESS records and replays how a harness used it, giving a reviewer a concrete run to inspect. [Explore LATTICE](https://github.com/giodl73-repo/LATTICE).

RADIX is the place I give mathematical and computational experiments room to develop. ROOT, SQUAREBIT, OXIGEN, MISER, and CONTOUR sit together because I often want to compare how a question is represented, what an implementation can compute, and what the result gives me reason to believe. These projects range across mathematics, experimental computing, and computational physics. SQUAREBIT is a concrete example. It asks what computing would look like with a cell whose four states sit at the corners of a square, then makes that idea executable so you can see what the representation buys you. [Read the SQUAREBIT experiment](https://github.com/giodl73-repo/RADIX/tree/main/projects/squarebit). [Explore RADIX](https://github.com/giodl73-repo/RADIX).

TENSOR began in RADIX with a question. How can a curve have eight points over both the field of five elements and the field of seven, yet give different coefficients in a modular form? [Try the point grid](https://giodl73-repo.github.io/TENSOR/one-curve.html#count), predict a new count and see what the calculation can establish. The [1,000-lesson course](https://giodl73-repo.github.io/TENSOR/) runs from undergraduate algebra through the Langlands program and arithmetic tensor geometry. Its [own repository](https://github.com/giodl73-repo/TENSOR) includes the lesson rubric and checks.

## Reusable libraries and tools

I tend to notice the same operations resurfacing across projects. I need to fetch something and know which copy I used. I want to point to a single part of a document. Another project needs to represent a set of connected places, or explain how a graph was divided. When those jobs recur, I give the common operation a library or a tool that can be understood on its own.

### Working with documents and assets

MDKIT is the entry point for my document tools. If you have a Markdown guide and want to see what a reader will get, `mdkit build guide.source.md` uses PROOF to produce HTML and report the output path. That is a small workflow with a useful property: after a failed build, the previous working file is still available and the failure is visible at the command line.

The suite also gives the other document jobs a home. MDPATH deals with addressing a place in a document. MDCROP selects a portion of a document or corpus. MDPORT packages document context for transfer, and SLICE handles queries over structured records and artifact views. The interesting question is what survives a handoff. When you take an excerpt into another tool, can the next person still identify where it came from and what was selected? [Explore MDKIT](https://github.com/giodl73-repo/MDKIT) or [load a Markdown example and export HTML in PROOF](https://giodl73-repo.github.io/MDKIT/proof/).

FLETCH is worth a look if your project keeps fetching the same data and you want to know exactly what is available. It can plan acquisition and reuse cached material, down to useful pieces such as a CSV sample or a ZIP member index. Its examples include naming a historical hockey season as a dataset and using an alias to point to the active one. [Explore FLETCH](https://github.com/giodl73-repo/FLETCH).

TIG addresses the other end of that problem. Once material becomes part of a collection or a production, you need to follow its relationships and versions. Think of a film assembly whose inputs have changed since the first cut. Which source and revision went with the cut you are looking at? TIG uses Git and git-annex to track that kind of asset history. [Explore TIG](https://github.com/giodl73-repo/TIG).

### Working with graphs

Once you turn a collection of places or objects into a graph, connections become something you can inspect and compute with. GRAPH is where I collect that reusable work. RLINE, RPLAN, and RCOUNT cover graph tooling, district-plan packages, and election count and audit work. An algorithmic change belongs in a library with its own evidence. For a hands-on example, open the RCOUNT workbench and inspect a synthetic election-count package. You can see how totals reconcile, which evidence checks pass, and what the audit can replay. [Open the RCOUNT workbench in GRAPH](https://giodl73-repo.github.io/GRAPH/rcount/).

METIS-CORE tackles the narrower job of graph partitioning in Rust. Partitioning gives you a way to divide a large graph into pieces while taking the connections between them into account. It is an example of the kind of operation I want to be able to discuss and test independently of any particular map. [Explore GRAPH](https://github.com/giodl73-repo/GRAPH) and [METIS-CORE](https://github.com/giodl73-repo/METIS-CORE).

## Sources and knowledge

A source earns its place in a project through the claim it supports. A citation may take a reader back to a document, but a project also needs to explain which version mattered and what the author took from it. A name can refer to different people in different records. The same person or place can appear under several names. Two apparently conflicting accounts might be describing different dates. I find these distinctions endlessly productive because they change what the evidence allows you to say.

### Following the record

ANNALS is where I explore the histories of people, institutions, and language. LUCIA, DUCHY, and LEXIS make it possible to enter that work through different subjects. FONTES deals with the source itself, including authority, permissions, and reuse decisions. That matters when a source starts in a research note and later becomes part of a dataset, a publication, or some other artifact. The distinction becomes practical when the source is a lecture note, an openly licensed book, or a reference that can only be cataloged. FONTES records which each item is and what can travel with it. [Open FONTES](https://github.com/giodl73-repo/ANNALS/tree/main/projects/fontes). [Explore ANNALS](https://github.com/giodl73-repo/ANNALS).

CANON takes up the identity problem. Imagine finding a subject in two records with different names, or seeing the same name used decades apart. To connect the records responsibly, you need a source-backed reason to believe they concern the same entity and a way to represent what changed over time. CANON holds that identity and continuity work at the root. Domain projects such as FAUNA and FLORA own the records and examples that give the problem a concrete shape. Start in the browser with a domain such as plants or animals, then look at how the catalog connects a subject to the sources that support its identity. [Explore CANON](https://github.com/giodl73-repo/CANON) or [open its workbenches](https://giodl73-repo.github.io/CANON/).

MAXIM is an encyclopedia organized as a set of volumes. The opening volume starts with water, fire, shelter, food, and healing, and even considers how you could copy the books by hand. Other volumes use maps and broad overviews to help you find your bearings before drilling into a topic. If you are curious where this project begins, the first volume gives a better answer than a list of subjects ever could. [Start with Volume 0](https://github.com/giodl73-repo/MAXIM/tree/master/read-this-first) or [browse MAXIM](https://github.com/giodl73-repo/MAXIM).

LEXICON is an encyclopedia of ways to decompose a problem. Look up a concept, choose the sense that fits, and compare the factors that shape it. Lexicon Reader explains the choices through worked questions, and the Atlas lets you see how a change in the evidence changes the answer. [Read Lexicon](https://giodl73-repo.github.io/LEXICON/) or [browse LEXICON on GitHub](https://github.com/giodl73-repo/LEXICON).

DEWEY is a Rust CLI that audits Dewey-classified collections from local TSV files. It compares catalogs, projects the effect of adding a batch, and reports what changed between snapshots. MAXIM was the first collection tested with it. [Try the synthetic catalog comparison](https://github.com/giodl73-repo/DEWEY#first-task).

## A way to read across the layers

Take a question about the effect of a change in access. Start with the baseline and ask where its boundaries or network data came from. Then ask the project to describe the change in terms you could apply a second time. A graph library can help compute something about the new state. A scenario record can help explain what was held fixed. The result can go into prose with enough detail for a reader to decide whether the comparison matches the original question.

That same reading habit works with a small creative example. Start with a scene in an assembly or a move in a saved game. Work backward to the source and the version that informed it. Then run the relevant part again if the project exposes it. Sometimes the useful discovery is a detail that was never recorded, such as which source supplied a line of text or which rule decided a tie. Those are concrete gaps to fix the next time around.

## Where to start

If you want to try something right away, pick a workbench and change one input that you understand. If you prefer a worked example, the walkthroughs show how to package a document, carry a LATTICE result into WITNESS, or review a REEL assembly. The project catalog in each host repository points to its source and guides when you want to see the details. [Browse the workbenches](https://giodl73-repo.github.io/NETWORK/) or [follow a walkthrough](https://giodl73-repo.github.io/NETWORK/journeys.html).

## Reach me

You can reach me at [giodl73@gmail.com](mailto:giodl73@gmail.com) or find me on GitHub as [@giodl73-repo](https://github.com/giodl73-repo).

## License

Original software uses MIT. Original non-software content uses CC BY-NC 4.0. Third-party material retains its own terms. See [LICENSE](LICENSE).
