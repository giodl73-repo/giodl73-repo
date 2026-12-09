# Standards for repositories that host named projects

Use this standard when a repository owns independently identifiable projects with their own inputs, builds, evidence, notices, or releases. A monorepo with several internal crates can still be a single product. The profile repository is the public front door.

## Ownership and navigation

- Put each named project under `projects/<id>/`. Keep independently reusable libraries under `crates/` where that is already the owning workspace convention. Keep historical import pins and upstream references in the project index or intake record.
- Lead the root README with the mission, project catalog, relationship to the rest of the portfolio, and the fastest working entry point. Explain whether each entry opens source or a live workbench. Keep project-specific setup with the project.
- Maintain a human-readable `projects/README.md` and a machine-readable `projects/catalog.json` using `portfolio.project-catalog.v1`. Each entry has a unique stable ID, short label, relative directory, canonical public source URL, and a verified workbench URL or null. List the owning project without sending readers to an archived repository for current instructions.
- Keep `.roles/ROLE.md`, a local project integration contract, and license scope discoverable from the root README. The project steward owns behavior and acceptance. The workspace steward owns entry points and releases. Review contract changes, rights, and evidence before publishing.

## Integration and acceptance

- Declare each relationship as a validated dependency, a published artifact handoff, or a planned integration. Record its owner, public entry point, version or revision, and a consumer check before calling it verified.
- Preserve source permissions and imported notices. Distinguish reviewed source, cached copies, and derived outputs. Changes to publication scope require evidence of the affected rights.
- Each change records the input revision, validation command, result, and any open evidence. Run the project’s documented checks and one affected consumer when changing a public contract. Historical reads and intentionally broken fixtures can remain tied to their original revisions.
- For a browser release, check startup, one representative workflow, and any affected share, export, or download. For WASM, record that the module loaded and the workflow ran. A source-only project can ship with catalog and project checks.
- Before opening a new route or archiving a source, verify the public destination and catalog entry at the live default revision. Verify the original public route again after archival when it remains part of the entry path.
- Verify changed Markdown links and whitespace before committing. Keep profile navigation current with the active inventory and point to named projects in their current homes. Point pinned historical examples to their exact revisions.

## Baseline evidence

ANNALS and CHARTER distinguish source rights and review ownership. GRAPH and MDVIEW have validated library or artifact consumers. NETWORK verifies browser paths across independently deployed workbenches. REEL and TAXLANE retain release checks at the application boundary. RULEYARD preserves independent game projects alongside shared libraries. LATTICE retains deterministic replay evidence. Use these practices together when applicable to a project.

## Workbench interaction contract

- Provide a ready-to-run public example or a clear instruction to load one. Enable the primary action only when its required input and runtime are ready. Use domain verbs such as Resolve, Inspect, Compare, or Replay consistently within the project.
- At desktop and mobile widths, let a keyboard user reach the first useful action and inspect the result. Keep input and evidence readable at their natural width with bounded scrolling where needed.
- Represent idle, loading, running, success, and recoverable failure explicitly. Stop or retry should preserve the current input where the engine supports it. Clear stale results and downloads when the input changes.
- Give results a visible interpretation boundary. Name each export by what it contains. Document whether a share link restores settings, synthetic input, or user-provided content.
- Keep the launcher and standalone entry paths usable. Test direct links and browser Back. Treat an iframe load, WASM startup, and a successful calculation as separate observations.
- Require a source-only quickstart with a concrete example, expected outcome, and applicable license. Document manual inspection when a project has a reference artifact rather than a runnable tool.

For a connected workflow, carry a named fixture across the owning tools and
verify the receiving step. Document the handoff format and any manual action.
For hosted releases, build from a pinned tree in the active host and verify
results and public downloads before changing the shared launcher route.

### Report engine readiness to the launcher

An embedded workbench may opt in with `engineStatus: true` in the launcher
catalog. Send `portfolio.workbench.status.v1` with the project ID and a state
of `ready` after the first usable result or `error` when startup fails. Use
the launcher's origin as the message target. The launcher accepts messages
from the selected frame and its registered origin. Keep any local input or
result data out of this message. Continue to provide the status and recovery
actions inside the standalone workbench.
