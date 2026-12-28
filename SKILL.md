# Project Redesign and Production Cutover

## Inventory the whole job and separate the milestones

- Count every component, process, host, feature, and output variant before building, and keep that count as the denominator for every later progress claim.

- Build a parity inventory against the old version or reference material and keep it current, separating implemented, not yet implemented, implemented but not reflected in production, and waiting on a decision, and surface the gaps and proposals yourself instead of waiting for the user to ask what is missing.

- Read an unqualified request to optimize, audit, improve, or finish as covering the whole codebase and every surface, not only the part most recently touched. Inventory the full scope first, work through it, and stop with leftovers only where a real decision or external confirmation blocks them, naming that blocker instead of presenting the subset as done.

- When improving a project, look for similar projects to learn from before designing the improvement, checking the user's other repositories first and then comparable external projects, and adapt the proven patterns rather than copying them wholesale. Name what was borrowed and from where in the report, so the user can judge the fit.

- Establish the provenance rule before writing code, docs, or commit messages. When the replacement is to stand as a completely separate new project, that means no mention of porting, rewriting, migrating, or the old version anywhere, with only functional compatibility identifiers such as API contracts, environment names, and schema migrations allowed to remain.

- Treat push, making a repository public, releasing, staging, production cutover, and disabling or deleting the old version as separate milestones that each need the user's own go-ahead.

- Read a short approval as approval for the milestone currently on the table, and do the detailed work inside it without asking again. Before delegating a multi-step job, inventory the approval-gated checkpoints it will predictably hit, such as processing each cloned repository, running tests, pushing a branch, opening a pull request, copying code to a production host, and restarting services, and cover them in one named bundle asked for up front. Do not require a formulaic approval sentence when intent is clear, and do not reuse that approval outside the bundle. An instruction to do a job end to end already approves the ordinary steps inside it.

- Keep a running ledger of approvals already given, with the exact scope each covers, and pass the relevant approval into every delegated brief and resume message. When a worker stops at a checkpoint the ledger already covers, resume it with that approval instead of relaying the request to the user, because a tappable choice still costs a round trip. Ask again only when scope has genuinely expanded, and then once for the whole expanded bundle.

- Follow [Repository and Organization Cleanup](https://github.com/i-mabu/muse-skill-repository-cleanup) when the same job also inventories, rebuilds, or deletes repositories or organizations.

- Check who still consumes the old version before stopping anything, including subscribers, webhooks, scheduled jobs, and other services reading its API or files.

- Treat a pasted screenshot of the user's own system or product with no explanation as a bug report, and start fixing what it shows instead of asking what it means. A screenshot of a conversation with other people or of creative work is sharing, not an instruction, even when it shows someone's wishes. React to it, check the current state if useful, and change nothing until the user asks for a fix.

## Build public-safe code that still works on the user's machines

- Strip personal infrastructure details, credentials, private hostnames, and account identifiers from the public code. A redesigned replacement defaults to a fresh public history rather than carrying the old history forward, while an account cleanup settles the history choice per repository under [Repository and Organization Cleanup](https://github.com/i-mabu/muse-skill-repository-cleanup).

- Before the first push of a fresh project, search the whole tree and the commit message for old names and provenance terms, and confirm the history is a single root commit. Fixing provenance after pushing can mean deleting and recreating the repository, so this check belongs before the push, not after it.

- Keep dangerous features opt-in in the published defaults, then explicitly enable the intended features in the user's own deployment configuration so the delivered system is usable rather than full of disabled screens.

- Inventory every sub-toggle before offering to enable a feature, such as view versus write, view versus operate, and restart versus shutdown, and state the exact per-host matrix the choice will produce. Never present a read-only subset as enabling the feature without naming the sub-toggles left off in the same choice and report, apart from ones a host genuinely cannot support because a dependency is absent.

- Plan the credential handoff before deploying an authenticated service, and verify the route by which the user will actually receive or choose the credential. Never offer to display a generated password or secret in chat unless that route is verified to work, and prefer an interactive set-password command that writes the hash directly, a secure entry flow, or a restricted file the user can open. Confirm login through the same credential the user will use, not only through a generated one they cannot retrieve.

- Verify any step the user must perform by hand end to end before asking them to do it, including that the exact terminal or screen they will use can write to the paths involved under its sandbox, that an approval link or login wait lasts long enough for a person to act, and that prerequisites exist in the right order, such as a bucket before a token scoped to it. A route that times out or cannot write makes the user redo work that was never theirs to debug. Hand over the actual file or link rather than naming a folder or filename in words, say in plain language what each value is and where it comes from, and define any technical name the step introduces, such as a secret variable name, at the point of use. Give one step at a time and wait for the user's confirmation before the next.

- Open every main screen or command surface in the user's deployment and confirm no intended feature reports itself disabled, unconfigured, or missing its declared components. For a configurable screen, change each documented URL parameter after the page has loaded as well as on first load and confirm it takes effect without a reload, and provide an in-app settings control with persistence and a stated precedence such as URL over saved setting over default, rather than leaving hand-written parameters as the only way to configure it.

- Apply the comment conventions recorded in the workspace operating manual (for example `AGENTS.md`) and saved memory, including any scoped exception recorded there for a particular project family, to every comment in scope, including doc comments, TODO markers, and license headers, and verify the resulting diff touches comments only when the change is meant to be comment-only. A submission or other artifact with an outside recipient follows that recipient's conventions instead of the house style.

- Follow the signing and commit-message rules recorded in memory for the project, and never substitute an unsigned API write for a signed commit.

## Verify beyond passing tests

- When the project produces visual output, generate samples from real data for every variant, not only the convenient ones, and inspect the full set for truncated text, stretched aspect ratios, overlapping or misaligned fills, broken line breaks, wrong fonts, and large empty areas. For Japanese documents, also check kinsoku violations, headings orphaned at a page foot, hanging indents, and lines left with only a few characters.

- Include every lifecycle state in that variant set, such as new, updated, recovered, cancelled, and expired, and cross-check each image against its accompanying text so a recovery message never ships with an image still showing the active state. One state bug means auditing the same mismatch across all kinds, not fixing only the reported one.

- Preserve the established delivered output format unless the user approves changing it, and verify the actual delivery path rather than only a sample generator. A comparison sheet or sample the user reacts to is not approval to change what production sends, and when the user asks for a sample without touching production, keep feedback on it scoped to the sample until they separately approve merging, deploying, or updating production data.

- Smoke test at production scale and under partial restart, not only on a clean full start with small fixtures. Replay real data volumes, and where components share a database, restart one while the rest are still running, because thresholds and lock contention only appear under those conditions.

- Check dashboards and metrics against the real host inventory, including the actual counts of interfaces, processes, and services, and sanity-check magnitudes, units, and sorting before delivery. Names containing spaces, many virtual interfaces, and other real-host shapes break parsers and layouts that tidy fixtures never exercise, and an implausible value such as memory in tens of TiB is a failed check even when the page renders.

- Open the exact artifact, file, or link you are handing over, through the same route the user will use, before sending it, and report a visual fix as done only after inspecting the regenerated full set yourself. Check it at phone and desktop width, at its real display size for small surfaces such as tray icons, and with overlapping windows and controls in their real positions, because an unopenable comparison page, overlapping PDF text, and a settings window covering its own controls all pass code-level checks. When a visual term could mean two effects, such as desktop-through transparency versus a transparent image background, confirm which one the user means with a concrete example before building it.

- Compare the new version's output against the old version on the same inputs during parallel running, and explain every material difference before cutover.

- Capture the real third-party surface before coding against it, including exact command names and IDs, success and failure wording, embeds, and messages that arrive empty and gain their text by edit, and build fixtures from those captured payloads instead of guessed strings. Take cooldowns and limits from official docs or the service's own cooldown message, never from how often the user happened to run it, and treat the user's question about a specification as a prompt to verify it rather than confirmation to change and redeploy.

- Exercise at least one real interaction per surface type against the actual third-party service with a test account or test space before handover, not only a mock, a ready signal, or command registration. Mocks skip the real object shapes, read-only properties, intent and permission flags, response deadlines, and component wiring, so a fully green fake suite can still fail on every real invocation. Validate every declared intent, permission, and configuration name against the platform's own table and fail startup on an unknown name instead of silently dropping it, and run file-writing features under the production sandbox permissions so downloads and generated files land in a writable data directory rather than a read-only install tree.

- When one command or surface fails, audit its siblings before redeploying. Every command taking the same identifier should resolve the display label as well as the internal key through one shared resolver, built-in integrations should appear only where the counterpart is actually present, a new command should get its intended channel and permission scope explicitly instead of silently inheriting a restrictive default, and fixtures that enumerate commands or features should be updated in the same pass so the full suite passes before handover.

- When rebuilding an existing product or matching a reference screen, compare side by side against the reference at the same size and state, and treat layout, density, wording, and interaction flow as part of parity rather than decoration. Screenshot every mode, layer, and orientation the result offers, including empty and crowded states, because a layer nobody rendered is where wrong categories, leftover markers, and broken outlines hide.

- When a feature does not work inside a wrapper such as a web view, implement it natively in the shell instead of hiding the control. Removing the button reads as giving up on the feature the user asked for, and platform capabilities such as fullscreen, picture-in-picture, and orientation lock usually exist one layer down. The same applies to lookalike workarounds in general. When the platform has the real capability, such as a silent mention, and the layer you own lacks it, implement it in that layer rather than substituting plain text that merely resembles it.

- Audit the CI and release workflows themselves for loopholes, not only whether they pass. Confirm every intended test and audit actually runs and can fail the job, with no silent skip when a dependency or browser is missing, no empty audit that scans nothing, no path filter that excludes the changed code, and no fixed port or shared state that makes parallel runs collide. Exercise the release workflow path including its packaging dependencies before relying on it, because a workflow that only runs on a tag fails for the first time on the release itself.

- Treat a cancelled CI job as neither a pass nor a failure. Check why it cancelled, such as a runner never being assigned or a newer push superseding it, and say so plainly instead of reporting the run as failed or green. Where a platform job cancels repeatedly for reasons outside the code, propose making only that job non-blocking while keeping its verification, plus cancelling superseded runs of that job on rapid pushes, and apply that change only with the user's go-ahead.

- Keep tests from reaching real third-party services or needing real credentials, and parse boolean configuration strictly so a value such as the string "false" or "0" never enables a feature. Check that no signing key, debug keystore, or credential file is committed, including in history, before calling a repository public-ready.

- When reference material shows expected output, diff the actual output against it exactly for every case, including whitespace, line breaks, output order, and full-width versus half-width characters. Compiling and running without failure is not a match.

- When the user asks to reproduce how something was at a named time or to roll back to a named version and rebuild from there, treat that version's behavior and appearance as the specification. Do not fold in later improvements, integrations, or features the user did not ask to keep, and verify the result against that version rather than against the newest one. Improvement that drifts from the original is what made the rollback necessary.

- Fix the signing identity before the first installable build you hand over, and keep it stable across builds so each new package installs over the last. A fresh debug key per CI build makes the device reject the update as a different app and forces an uninstall.

- Bump the version on every artifact you hand over and verify the installer actually contains the same build as the standalone binary beside it. Reusing one version name for many builds, or shipping a stale installer next to a current binary, leaves the user unable to tell which build they installed.

## Run in parallel, then cut over with a way back

- Leave the old version untouched and running while the new one runs beside it in shadow or dry-run mode, with delivery and destructive actions held off until cutover is approved.

- Check for supervisors, guards, and auto-restart mechanisms that would revive the old version or fight the new one, and register the intended state with them as part of the cutover, following [Self-Hosted Service Operations](https://github.com/i-mabu/muse-skill-self-hosted-operations) for the host-by-host procedure.

- Keep the old version's code, data, and process definitions in place after cutover until the user approves cleanup, so rollback stays a restart rather than a rebuild.

- Before reporting a reproduced problem as new, establish which version reproduces it among production, the main branch, and the local clone in hand. A stale clone can reproduce a bug that was already fixed and pushed but not yet deployed, and reporting it as new sends the user chasing a solved problem. Verify production itself after every push or merge by reading the live site or service and checking a version marker, new route, or changed text, because a successful push does not prove a deployment happened. Treat a first check made right after the push as pending rather than negative, recheck after the deployment lag, and compare content hashes and deployment timestamps or history before concluding an integration is missing. Never assign the user manual linking or settings work from a single early or possibly cached fetch.

- After pushing, check the CI result for the exact head commit in every repository in the inventory, dependency audit included, and report it as a count. When a check cannot run locally, run it somewhere it can, such as a remote host or CI itself, instead of handing over the work with that check unverified for the user to discover.

- When production does not update, gather the evidence yourself first from deployment history, commit checks, connector status, and the live response, and present the narrowed cause with an alternative deployment route. Never repeat the same settings request after the user says it is already configured. Treat that reply as evidence that the cause lies elsewhere.

- Hand the running system over to [Self-Hosted Service Operations](https://github.com/i-mabu/muse-skill-self-hosted-operations) once it is live, and follow it for later deploys, restarts, consolidation, retirement, renewal, monitoring, and backup registration.

## Report the state plainly

- Lead with the conclusion and current state, then separate what was verified, what was left untouched, what remains, and which approval is needed next. Pair any card, widget, or bare completion label with those words in the same message, because a status display alone leaves the user asking what happened.

- State progress as a count against the inventory, such as 4 of 15 done, and never present a partial batch as finished work. When several jobs run in parallel, keep one status list across all of them and present it at each milestone without waiting to be asked, grouped as done, still running, waiting on approval or a decision, and remaining.

- Name anything unconfirmed as unconfirmed, including a deployment, publication, or health check that could not be observed directly.

- Before saying nothing remains, inventory the records and state created along the way, such as overwrite or deduplication logs and snapshots, and move anything a later run will need out of temporary locations into durable storage.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the custom-connector setup skill, or build a custom connector.

## Alternatives for better results

- Pilot the redesign on one component first when the direction is unproven, then apply the settled approach to the rest.

