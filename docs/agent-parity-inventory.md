# Agent feature inventory: Touka, Devin, and OpenClaw

Dated discovery pass, 2026-11-05, revised after reading every source file in `server/` and
`packages/` at commit `25534c7`.

This document is about **features**: what a user can do today, and what a Devin or OpenClaw user can
do that a Touka user cannot. `docs/devin-parity.md` remains the evidence ledger and completion
contract. Nothing here claims parity.

## How to read this

- **Status** refers only to what is reachable today, verified in code: `yes` (a user can do it),
  `partial` (a narrower thing with the same name), `no` (absent), `dead` (implemented and tested,
  but nothing calls it — see Part B).
- Every `yes` cites the file and line range I read. A `yes` with no evidence is not a `yes`.
- Vendor columns list documented surface only, cited to the vendor's own page.
- **Substrate** marks whether Pi Durable already provides the primitive a feature would be composed
  from. This is the difference between "write a feature" and "build a subsystem", and it is the
  column that decides cost.

## Baseline

| Reference                       | Retrieved  | Where                                                                                                                                         |
| ------------------------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Touka source                    | 2026-11-05 | every `.ts` under `server/` and `packages/`, 8,536 lines                                                                                      |
| Touka working tree              | 2026-11-05 | **not HEAD**: `HEAD` is `25534c7` and the tree carries uncommitted changes, including a removed `server/touka.config.ts` and `defineConfig()` |
| Pi Durable 1.5.0                | 2026-11-05 | `node_modules/@earendil-works/pi-durable/dist/*.d.ts`                                                                                         |
| Devin Cloud (94 pages)          | 2026-11-05 | https://docs.devin.ai/_llms/en/cloud.txt                                                                                                      |
| Devin API v3 (314 pages)        | 2026-11-05 | https://docs.devin.ai/_llms/en/api.txt                                                                                                        |
| Devin Desktop/CLI (96 pages)    | 2026-11-05 | https://docs.devin.ai/_llms/en/desktop.txt (index only, via `llms.txt`)                                                                       |
| OpenClaw docs (full site index) | 2026-11-05 | https://docs.openclaw.ai/llms.txt                                                                                                             |
| OpenClaw feature list           | 2026-11-05 | https://docs.openclaw.ai/concepts/features                                                                                                    |

## Part A — What Touka can do today

42 features, each verified. The "Limit" column is the constraint a user hits, not a bug.

### Conversation and control

| #   | Feature                                       | Status | Evidence                              | Limit                                                           |
| --- | --------------------------------------------- | ------ | ------------------------------------- | --------------------------------------------------------------- |
| 1   | Slack mention starts work                     | yes    | `trigger-slack/src/index.ts:110`      | allowlisted humans only; bots and subtypes ignored              |
| 2   | Slack thread follow-up without a mention      | yes    | `:164`, `addressed.ts`                | classifier threshold 0.6; any failure stays silent              |
| 3   | Thread context replay for missed messages     | yes    | `:165-177` `withContext(unseen(...))` | text only; no attachments                                       |
| 4   | `!status`                                     | yes    | `trigger-slack/src/index.ts:149-151`  | a state projection; cannot answer questions                     |
| 5   | `!stop`                                       | yes    | `ledger.ts` `stopping()`              | does not undo completed external effects                        |
| 6   | `!continue`                                   | yes    | `pi-durable.ts` `continueOperation`   | refused while busy                                              |
| 7   | `!steer`                                      | yes    | `pi-durable.ts` `whenBusy: "steer"`   | refused when idle                                               |
| 8   | One automatic progress message per operation  | yes    | `claimDelivery` progress branch       | at most once a minute; no plan, no steps                        |
| 9   | Native Slack markdown (blocks, tables, lists) | yes    | `connector-slack/src/index.ts:74-86`  | 12,000 characters; no files                                     |
| 10  | Reaction signals (eyes, warning, confused)    | yes    | `trigger-slack`, `connector-github`   | fixed set                                                       |
| 11  | Operator delivery inspection                  | yes    | `trigger-slack/src/index.ts:38`       | admin token only                                                |
| 12  | GitHub comment starts work                    | yes    | `trigger-github/src/index.ts:120-200` | `issue_comment` and `pull_request_review_comment`, created only |
| 13  | GitHub reply in place                         | yes    | `:262`                                | review-comment thread vs issue comment                          |
| 14  | GitHub actor / repo / installation gating     | yes    | `:150-190`                            | 20/min per actor, 100/min per process                           |
| 15  | Discord `/ask`                                | yes    | `trigger-discord/src/index.ts:104`    | guild + actor allowlist; no DMs, no mentions                    |
| 16  | Authenticated webhook submit                  | yes    | `trigger-webhook/src/index.ts`        | session must be in the caller's allowlist                       |
| 17  | Deterministic session mapping                 | yes    | each trigger                          | Slack thread, `repo#number`, or Discord channel = one session   |

### Model and run behaviour

| #   | Feature                                          | Status  | Evidence                                      | Limit                                                 |
| --- | ------------------------------------------------ | ------- | --------------------------------------------- | ----------------------------------------------------- |
| 18  | Provider/model catalog and per-session pick      | yes     | `index.ts` `/api/models`, `PUT .../model`     | configured providers only                             |
| 19  | Operator-defined providers                       | yes     | `provider-config.ts`, `operator-providers.ts` | three JSON API shapes; native `createProvider()` seam |
| 20  | Retry, restart limit, tool-round ceiling         | yes     | `config.ts`                                   | 2 retries, 3 restarts, 80 rounds                      |
| 21  | Compaction scaled per context window             | yes     | `models.ts` `compactionOverrides`             | 10% reserve, 15% keep, 20% background                 |
| 22  | Reply in the user's language                     | yes     | `config.ts` `REPLY_LANGUAGE`                  | always appended                                       |
| 23  | Coding, review and PR policy in the prompt       | yes     | `config.ts` `instructions`                    | prompt-level only, no enforcement                     |
| 24  | `beforeTool` blocking hook                       | partial | `pi-durable.ts:67-84`                         | the seam exists; `config.beforeTool` is unset         |
| 25  | Workspace checkpoint after `bash`/`write`/`edit` | yes     | `sandbox/checkpoint.ts`                       | 30-day snapshot retention                             |
| 26  | Secret-free progress projection                  | yes     | `progress.ts`                                 | tool names only                                       |

### Tools

| #   | Feature                      | Status | Evidence                               | Limit                                                |
| --- | ---------------------------- | ------ | -------------------------------------- | ---------------------------------------------------- |
| 27  | `read`/`write`/`edit`/`bash` | yes    | `pi-durable.ts:105` + `sandbox/env.ts` | inside the container only                            |
| 28  | `web_search`                 | yes    | `pi-durable.ts:106` Exa via Workers AI | needs the `AI` binding                               |
| 29  | `web_fetch`                  | yes    | `:107`                                 | needs the `AI` binding; no reader extraction         |
| 30  | `browser`                    | yes    | `:113`, `agents/browser/pi`            | needs `BROWSER` + `LOADER`; no saved profile         |
| 31  | Code mode                    | yes    | `:119-128`                             | needs `CODEMODE_SANDBOX`; 120s                       |
| 32  | MCP client                   | yes    | `server/src/tools/mcp/index.ts`        | Streamable HTTP only; header secrets; 256 KiB result |

### Environment, delivery, control plane

| #   | Feature                                        | Status | Evidence                            | Limit                                         |
| --- | ---------------------------------------------- | ------ | ----------------------------------- | --------------------------------------------- |
| 33  | Per-session container                          | yes    | `sandbox/image.ts`                  | fixed 1 vCPU / 4 GiB / 16 GB                  |
| 34  | GitHub egress with per-repo token scoping      | yes    | `sandbox/policy.ts`                 | GitHub hosts only; others go direct           |
| 35  | Snapshot survives a runtime upgrade            | yes    | `sandbox/container.ts`              | 30 days                                       |
| 36  | Serialized container operations                | yes    | `sandbox/container.ts`, `serial.ts` | one at a time                                 |
| 37  | Team bearer auth, per-member session allowlist | yes    | `auth.ts`                           | fails closed without `TEAM_AUTH`              |
| 38  | Session control API                            | yes    | `index.ts`                          | no pagination, no tags, no archive            |
| 39  | WebSocket event stream with backpressure       | yes    | `stream.ts`                         | 8 sockets, 256 KiB frames, no replay          |
| 40  | Durable accept and operation dedupe            | yes    | `pi-durable.ts` `accept`            | conflicting reuse returns 409                 |
| 41  | Delivery ledger with retry and expiry          | yes    | `ledger.ts`, `outbox.ts`            | 6 attempts, 24 h, 20 s per attempt            |
| 42  | Stop fence against later input                 | yes    | `pi-durable.ts` `enqueue`           | 24 h fallback if cancellation never completes |

## Part B — What a user cannot do yet

Grouped by what a person actually tries, not by subsystem. "Substrate" says whether Pi Durable
already supplies the primitive.

### B1. Ask, correct, and approve

| What the user tries                         | Devin                            | OpenClaw                                                       | Touka                                                   | Substrate                |
| ------------------------------------------- | -------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------- | ------------------------ |
| Ask "what are you doing?" in words          | Session tools, side chats        | `/btw`, side chat                                              | `partial` — `!status` only, and it cannot answer        | `InboxDoc`, documents    |
| Approve or refuse one dangerous action      | Blueprint changes need approval  | exec approvals with remembered answers, channel approval cards | `no` — `beforeTool` can block, but nothing asks a human | `TaskGraphState.waiting` |
| Get asked for a missing credential          | Asks during testing and saves it | `secrets` tool with handles                                    | `no`                                                    | documents                |
| Say "stop, do it this way instead" in words | Intervene and redirect           | steering queue                                                 | `partial` — `!steer`, but no natural-language routing   | `whenBusy: "steer"`      |
| Resume an interrupted task by replying      | Resumes on any new message       | restart recovery, session continuation                         | `no` — must know `!continue`                            | `ConversationIdle`       |
| Read the plan before work starts            | Progress tab and worklog         | progress card, `/goal`                                         | `no`                                                    | documents                |

### B2. Send and receive real material

| What the user tries                    | Devin                              | OpenClaw                                   | Touka                            | Substrate                      |
| -------------------------------------- | ---------------------------------- | ------------------------------------------ | -------------------------------- | ------------------------------ |
| Paste a screenshot or a log file       | Slack attachments, attachments API | images, audio, video, documents in         | `no` — trigger input is a string | `ImageProcessor`, `InputEntry` |
| Get a screenshot, diff image, or video | screenshots, annotated test video  | media out with per-channel payload shaping | `no` — Slack posts text only     | —                              |
| Get a file back                        | attachments API                    | files across channels                      | `no`                             | —                              |
| Talk instead of typing                 | voice mode                         | Talk, STT/TTS, voice calls                 | `no`                             | —                              |

### B3. Give the agent GitHub powers

This is the largest single finding of this pass.

| What the user tries                   | Devin              | OpenClaw              | Touka                                                                                       |
| ------------------------------------- | ------------------ | --------------------- | ------------------------------------------------------------------------------------------- |
| Open a pull request                   | native             | `git`/`gh` in sandbox | `partial` — the model runs `git push` and `curl` per the system prompt; nothing verifies it |
| Review a pull request with findings   | Devin Review       | autoreview            | `partial` — prompt instruction, model does it by hand                                       |
| Read CI logs and fix a failure        | check-run triggers | plugin                | `partial` — `bash curl` if it thinks of it                                                  |
| Comment, label, request reviewers     | native             | —                     | `dead` — implemented, unreachable                                                           |
| Search the code of another repository | —                  | —                     | `dead`                                                                                      |
| Commit many files in one operation    | —                  | —                     | `dead`                                                                                      |

`packages/connector-github` implements **22 authorized, tested operations**: `readFile`,
`createBranch`, `writeFile`, `openPullRequest`, `getIssue`, `getPullRequest`, `createIssue`,
`comment`, `reviewPullRequest`, `replyReviewComment`, `listFiles`, `searchCode`, `archive`,
`getChecks`, `getJobLog`, `commitFiles`, `updateIssue`, `addLabels`, `updatePullRequest`,
`requestReviewers`, `react`, `reply`. A grep across `server/` and `packages/` finds **only `react`
and `reply` called** — 20 operations are dead code. The `github_*` tools were removed on purpose in
`b742d7a` ("git, gh and curl in the sandbox replace them"), but the connector was left intact.

The consequence is a split brain. The agent gets GitHub access through an egress proxy that mints
repository-scoped tokens (`sandbox/policy.ts`), while a fully typed, grant-checked, rate-limit-aware
client sits unused. The proxy path gives the model `curl` and a prompt; the client path would give it
`getChecks` with a five-minute token and no way to leak it into the transcript.

### B4. Work in parallel

| What the user tries                     | Devin                          | OpenClaw                                  | Touka | Substrate                                     |
| --------------------------------------- | ------------------------------ | ----------------------------------------- | ----- | --------------------------------------------- |
| Split a big task into parallel children | managed Devins, one VM each    | `sessions_spawn`, thread-bound sub-agents | `no`  | `TaskGraph`, tasks owning conversations       |
| Run a recorded, resumable fan-out       | dynamic workflows (Python)     | Swarm from code mode                      | `no`  | `TaskGraph` + code mode                       |
| Work on two branches at once            | separate sessions              | managed worktrees                         | `no`  | one container per session, no second checkout |
| Get told when a child finishes          | coordinator wake on completion | announce chain                            | `no`  | task `waiting` + join policy                  |

### B5. Remember and reuse

| What the user tries     | Devin                                                | OpenClaw                                               | Touka                                                                                        | Substrate                         |
| ----------------------- | ---------------------------------------------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------------- | --------------------------------- |
| Have a correction stick | memory drive, `MEMORY.md`, provenance, dreaming      | SQLite memory with provenance, dreaming, active recall | `no`                                                                                         | `defineDoc`                       |
| Reuse a procedure       | `.agents/skills/<name>/SKILL.md`, scoped, `@skills:` | skills with precedence and gating                      | `partial` — the system prompt says to read `.agents/skills`, but nothing loads or gates them | `defineExtension`                 |
| Ask about the codebase  | Ask Devin, DeepWiki, repository index                | session and memory search                              | `no`                                                                                         | BM25 `search.d.ts`                |
| Find an old session     | session list, insights                               | session search                                         | `no`                                                                                         | `EntryQuery`, `ConversationQuery` |
| Forget something        | "forget that I prefer npm"                           | `memory forget` with deletion boundaries               | `no`                                                                                         | documents                         |

### B6. Run without being asked

| What the user tries                        | Devin                                               | OpenClaw                                     | Touka | Substrate                         |
| ------------------------------------------ | --------------------------------------------------- | -------------------------------------------- | ----- | --------------------------------- |
| Schedule recurring work                    | schedule trigger, cron, one-time                    | cron automations with pacing and run history | `no`  | `TaskGraphState.sleeping`, timers |
| Define "when X happens, do Y" without code | automations: trigger, conditions, preflight, action | automations, webhooks, Gmail/IMAP, hooks     | `no`  | timers + documents                |
| Have it watch a channel and triage         | triage Devin, Devin Oncall                          | standing orders, standing intents            | `no`  | background tasks                  |
| See what ran overnight                     | automation run history, email on failure            | run history, delivery modes, failure alerts  | `no`  | documents                         |

### B7. Watch, take over, and verify

| What the user tries                    | Devin                                     | OpenClaw                                             | Touka                                                                                    |
| -------------------------------------- | ----------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Open a terminal in the agent's machine | writable terminals, command history       | operator terminal, Control UI panels                 | `no`                                                                                     |
| Edit the code while it pauses          | full IDE takeover                         | desktop VNC, editor ACP                              | `no`                                                                                     |
| Reuse a logged-in browser session      | saved browser profile per org             | named browser profiles, extension for signed-in tabs | `partial` — `browser` keeps tabs and logins within one conversation, not across sessions |
| Watch a recorded test of the change    | annotated screen recording with auto-zoom | Mantis visual evidence                               | `no`                                                                                     |
| Open the running app                   | preview through the web app               | Portals                                              | `no`                                                                                     |

### B8. Connect more systems

| What the user tries                                                         | Devin                                          | OpenClaw                         | Touka                                                |
| --------------------------------------------------------------------------- | ---------------------------------------------- | -------------------------------- | ---------------------------------------------------- |
| Notion pages                                                                | MCP                                            | MCP                              | `partial` — only if the operator wires an MCP server |
| Jira / Linear tickets                                                       | native integrations, label and assign triggers | —                                | `no`                                                 |
| GitLab / Bitbucket / Azure                                                  | native, including self-managed                 | —                                | `no`                                                 |
| Email                                                                       | —                                              | IMAP reader, Gmail Pub/Sub       | `no`                                                 |
| Teams, Google Chat, Matrix, Signal, WhatsApp, iMessage, Telegram, SMS, LINE | Teams only                                     | ~29 channels                     | `no`                                                 |
| Voice or video calls                                                        | —                                              | Meet, Teams, Zoom, Slack huddles | `no`                                                 |

### B9. Get proof and operate

| What the user tries                | Devin                               | OpenClaw                                        | Touka                                              |
| ---------------------------------- | ----------------------------------- | ----------------------------------------------- | -------------------------------------------------- |
| See who did what                   | audit, analytics, custom roles      | audit ledger, decision receipts                 | `no`                                               |
| See what it cost                   | ACU usage, budgets, per-user limits | usage tracking per provider and model           | `dead` — `UsageDoc` exists in Pi, nothing reads it |
| Trace a bad run                    | session insights                    | OpenTelemetry, Prometheus, trajectory bundles   | `no`                                               |
| Have it self-check a broken deploy | —                                   | `doctor` with detect/repair, diagnostics export | `no`                                               |
| Restore after a disaster           | —                                   | backups, offsite copies, guarded upgrades       | `partial` — sandbox snapshot only                  |

## Part C — Why these are compositions, not subsystems

Pi Durable already supplies the load-bearing primitives. Reading
`node_modules/@earendil-works/pi-durable/dist/*.d.ts`:

| Primitive                     | Where                                                            | What it gives                                                                                                                                                   |
| ----------------------------- | ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Typed durable documents       | `documents.d.ts` — `defineDoc`, `defineDocFamily`                | Versioned, migratable JSON at session, conversation, or task scope, with rewind and watchers. A plan, goal, memory note, automation, or audit record has a home |
| Transactions and queries      | `Storage`, `Tx`, `DocumentQuery`, `EntryQuery`, `Cursor`, `Page` | Ordered scans and paged reads, not just key lookup                                                                                                              |
| Durable task graph            | `harness/task-graph.d.ts`                                        | Child tasks with phases, `waiting` on others with a join policy, `sleeping` until a clock time, `background` tasks, tasks owning conversations                  |
| Crash and eviction resilience | `Settings.restartLimit`                                          | A task cut off by a crash or eviction re-runs; one whose state never changes ends at `restart_limit` instead of looping                                         |
| Tool and prompt interception  | `hook`, `wrapTool`, `wrapSection`, `ToolControl`                 | Before/after tool, request and body hooks, `afterRun` background tasks, `addTools`, `terminate`, context reset                                                  |
| Tool search and bounds        | `search.d.ts` (BM25), `truncate.d.ts`                            | Ranked catalog search, bounded results                                                                                                                          |
| Usage ledger                  | `harness/usage.d.ts` — `UsageDoc`                                | Per-model and per-tool counters committed with each response                                                                                                    |
| Durable inbound queue         | `harness/inbox.d.ts` — `InboxDoc`                                | Ordered input, `whenBusy: "steer"`, `whenIdle: "reject"`, `InputEntry` author data                                                                              |
| Images                        | `images/`, `ReadToolOptions.images`                              | Resize and re-encode to provider limits from one option                                                                                                         |
| Timers                        | `timers.d.ts` — `SetTimer`                                       | Foreground and background timers with a host-declined fallback                                                                                                  |

Three earlier claims in this document were wrong and are withdrawn:

- **"No durable state."** `defineDoc` supplies it. What is missing is the definition of each document, not a place to put it.
- **"No extension seam."** `defineExtension`/`defineTool`/`createRegistry` is the seam, and
  `server/src/registry.ts` already enforces collision and cap rules. What is missing is a loader that
  turns `SKILL.md` and plugin manifests into registrations.
- **"No policy layer."** `hook`, `wrapTool`, and the wired-but-unset `config.beforeTool` are the layer.
  The sandbox plus resource grants are proportionate for today's tools. What is genuinely missing is
  one feature: a human approval step before an effect that leaves the sandbox.

## Part D — Feature sequence

Ordered so each stage produces a feature a user can try, and the expensive stages are those where
the substrate is already paid for.

| Stage           | Features shipped                                                                                                  | Done when                                                                        |
| --------------- | ----------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| 1. Wire GitHub  | Expose the 20 dead connector operations as tools with grants; keep egress for `git push` only                     | "Check CI on PR 12 and fix it" works without the model inventing `curl` commands |
| 2. Ask and plan | Natural-language intent routing; a plan document rendered into the progress message; `ask_user` as a waiting task | A long task is understandable and correctable before it finishes                 |
| 3. Material     | Attachments in (Slack files, images) and out (screenshots, files); image downscaling via `ReadToolOptions.images` | Someone can send a screenshot and receive a screenshot                           |
| 4. Reuse        | `MEMORY.md` document with provenance and a forget path; `SKILL.md` loader into the registry                       | A correction or a skill from one session changes the next                        |
| 5. Autonomy     | Cron store over `sleeping` tasks; approval before any outward effect; run history                                 | A weekly job runs unattended and its failures are visible                        |
| 6. Parallel     | Child conversations on the task graph with a join policy; coordinator wake                                        | A 3-way split reconciles into one result and one report                          |
| 7. Proof        | A task-level eval harness; `UsageDoc` surfaced; trajectory export                                                 | Every feature above has a scenario that fails when its code is removed           |
| 8. Takeover     | Terminal and editor access; saved browser profile; preview URLs                                                   | A human intervenes mid-run and the agent resumes with the change                 |
| 9. Reach        | Second SCM or ticketing integration; MCP OAuth; MCP server mode; OpenAI-compatible endpoint; A2A                  | An outside agent and an outside client can both drive Touka                      |

Deliberately not in this sequence, and worth naming so they stop reappearing: channel breadth beyond
Slack/GitHub/Discord, media generation, voice and telephony, meeting attendance, mobile nodes,
marketplace hosting, multi-org federation, and the Web console.

## Part E — Things not to build

- ACU-style billing units. That is a pricing instrument, not a capability.
- A second execution loop for parallel work. OpenClaw and Devin both orchestrate the _same_ loop with
  different session ownership; a second loop would violate the Pi-ownership decision in `CONTEXT.md`.
- A vendor-name compatibility layer (`@skills:` syntax forks, Devin-shaped routes). Match outcomes.
- Any security property that depends on the model obeying the prompt. If it is not enforced outside
  the model, it does not exist — `config.beforeTool` is the honest seam.
- Feature-for-feature channels. Each channel is a durable-ingress contract and costs more than its
  row in a table suggests.
- Re-implementing the 20 dead GitHub operations as prompt instructions. They are already written.

## Part F — Decisions and open questions

Settled by the owner on 2026-11-05:

- **Single-tenant, self-hosted for one organization.** No auth database, no per-user memory, no RBAC.
  Trigger actor allowlists plus `InputEntry` author data are enough attribution.
- **Policy is proportionate, not universal.** The sandbox is the blast-radius boundary; that is an
  accepted trade. A human approval step is needed only where an effect leaves the sandbox.
- **Durability is Pi Durable's job.** Resume after interruption is a platform property.

Open:

1. **What "general agent" means here.** The feature list above is a coding agent's. A general agent
   adds a rolling main session, proactivity, media, and devices. Self-hosting settles tenancy, not this.
2. **GitHub through tools or through the sandbox.** Stage 1 assumes tools. Keeping the egress proxy for
   `git push` and moving reads and writes to typed tools is a smaller, safer surface — but it is a
   change of direction from `b742d7a`.
3. **Memory scope.** Workspace-shared or per-conversation, now that personal memory is out of scope.
4. **Autonomy ceiling.** Which effects may ever run unattended. This sizes the approval feature.
5. **Verification budget.** The completion contract wants a passing scenario per capability at HEAD.
   Is a real-service receipt required for every one, or only for the externally visible ones?

## Verification

- Touka rows: the cited file and line range **as found in the working tree on 2026-11-05**, which is
  ahead of `HEAD` (`25534c7`). The tree at that moment changed `config.ts` (removed `defineConfig` and
  the `touka.config.ts` override file, changed the default model) and touched `pi-durable.ts`,
  `models.ts`, `env.ts`, `addressed.ts`, and `cloudflare.config.ts`. Those uncommitted edits are not
  mine and their intent is unverified. For the dead-operation claim,
  `grep -rn "\.<op>(" packages server --include=*.ts` finds no caller outside
  `packages/connector-github/src/index.ts`.
- Vendor rows: the cited page, at the URL, on the retrieval date.
- Pi rows: `node_modules/@earendil-works/pi-durable/dist/index.d.ts` and the named subpath.

No acceptance scenario is attached, because none of this is implemented. When a feature moves into
implementation, its scenario belongs in `docs/devin-parity.md`, not here. Part C is the section most
likely to age: re-read Pi Durable's `index.d.ts` before treating any Part B row as work.
