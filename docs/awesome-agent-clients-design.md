# awesome-agent-clients — Design / Spec

**Date:** 2026-06-24
**Status:** Approved direction (platform-based), research-informed v1.

## Purpose

A curated GitHub "awesome list" of **AI coding-agent clients and orchestrators** — the
GUI / CLI / TUI / mobile / web / IDE apps that **wrap, run, manage, or orchestrate** coding
agents (Claude Code, OpenAI Codex, Gemini CLI, OpenCode, Aider, Cursor CLI, Amp, etc.).

The coding agents themselves are **out of scope** as primary entries; they appear only in a
"Related" section as the things being managed.

## Scope rules (inclusion criteria)

A tool is **in scope** if it:

1. Wraps / runs / manages / orchestrates one or more *external* coding agents, AND
2. Is a real, reachable product (official site and/or public repo), AND
3. Is not merely the agent itself, a fork/mirror of a listed tool, or a duplicate entry.

Borderline handling:
- Tools that are an agent **and** ship an orchestrator (e.g. Cline + its Kanban app) are kept,
  pointing at the orchestrator component.
- Tools with their own agent loop but fleet-management UX (e.g. Coder `mux`) are kept with a note.
- Pure observability/session viewers (no agent control) are kept in a dedicated **companion** section,
  clearly labelled.
- General-purpose assistants / DAG frameworks / sandbox infrastructure (Goose, OpenClaw, FleetQ,
  AgentTier, Hermes Agent) are **out of scope** → "Related".
- Adjacent env/profile/worktree helpers that support agent workflows but don't run/manage the
  agents (e.g. `codex-profiles`, git-worktree wrappers) → **Related › Adjacent tooling**, not the
  main list.

## Repository structure

```
awesome-agent-clients/
├── README.md            # the list (badge, intro, scope, legend, TOC, entries)
├── CONTRIBUTING.md      # inclusion criteria + entry format + PR steps
├── CODE_OF_CONDUCT.md   # Contributor Covenant
├── LICENSE              # CC0-1.0
├── docs/
│   └── awesome-agent-clients-design.md   # this file
└── .github/
    ├── PULL_REQUEST_TEMPLATE.md
    └── ISSUE_TEMPLATE/
        └── suggest-a-tool.md
```

## README section taxonomy (platform-based, the agreed primary axis)

1. Desktop & multi-platform clients
2. Terminal & CLI orchestrators (TUI + CLI-first)
3. IDE & editor plugins (Neovim, JetBrains, Obsidian, …)
4. Web & self-hosted dashboards
5. Cloud & hosted control planes
6. Mobile & remote-control clients (added 2026-07; phone/remote clients)
7. Session viewers & companion tools (observe, don't control)
8. Archived / notable (historical reference)
9. Related: agents, frameworks & protocols (managed agents, MCP, ACP)

Each tool is listed in its single most-appropriate section. A compact metadata sub-line
surfaces repo · license · platforms · supported agents · the one or two distinctive features —
because, per the brief, the right way to record a tool depends on what it actually does.

## Entry format

```
- [Name](best-url) — one neutral sentence (no marketing superlatives). <emoji> [![★](shields.io stars badge)](repo/stargazers)
  - `owner/repo` (or `closed-source`) · License · Platforms · Agents: … · *Distinctive:* …
```

Each entry carries a live shields.io GitHub-stars badge, and **entries are sorted by star
count (descending) within each section** as a transparent adoption signal. Closed-source
products have no badge.

## Curation by adoption (star threshold)

GitHub stars are used as a rough adoption proxy. Tools with **fewer than ~50 stars** are held
back from the main list unless they are uniquely notable; genuinely novel tools can be added
sooner. Star count is a signal, not a quality verdict.

Two badge caveats are documented in the README: the **Cline (Kanban)** badge points at the
orchestrator repo (the parent project is far larger), and the **Oz** badge counts the whole
Warp client rather than Oz alone.

## Provenance & data quality

- Compiled from a multi-agent research workflow (June 2026): ~418 raw candidates → 210 unique
  tools discovered; 49 deeply researched in round 1 + 24 in a gap-fill round (editor-embedded
  + cloud/hosted). Every listed tool was confirmed to exist via an official site and/or repo.
- Entries were later fact-checked against each project's README/site (existence, license,
  platforms, supported agents, MCP/ACP, and feature claims) and corrected (June 2026). The
  feature-level pass found 11 entries with major overstatements (e.g. inflated agent counts,
  unsupported MCP tags, fabricated features) and 13 with minor ones — all fixed. Star counts /
  versions / dates remain point-in-time and may drift; corrections via PR are welcome.

## Star counts (read from GitHub API, 2026-06-29)

All listed repos had their `stargazers_count` read directly from the GitHub API during build,
which also re-confirmed each repo exists. Notable: `multica-ai/multica` is real and large
(~37.7k★) → promoted into the list (Web & self-hosted). Top of list: `cline/cline` (~64k),
`warpdotdev/warp` (~62k), `BloopAI/vibe-kanban` (~27k), `manaflow-ai/cmux` (~23k),
`winfunc/opcode` (~22k, but last push 2025-10).

### Excluded for low adoption (< ~50 stars)

Dropped from v1 (recorded here so reviewers know they were considered, not missed):

- `rickywo/Formic` (~41★) · `codika-io/clave` (~31★) · `NikiforovAll/claude-code-kanban` (~30★) ·
  `rayzhudev/vibecraft` (~26★) · `bdkent/clauditor` (~4★).

## Known pending / earlier exclusions

- **CliDeck** — appeared in discovery but lacked a verified entry → omitted from v1.
- Excluded as too immature / confusing: `swmcc/agentic.nvim` (Pamoja, ~2★),
  `sajithdilshan/agent-cli-plugin` (~0★), `craigsc/cmux` & `EtanHey/cmuxlayer` (name collision / niche).
- ~160 discovered tools were never researched (round 1 capped at 50). Long-tail follow-up welcome.

## 2026-07 update — additions, promotions, corrections

Second discovery pass (2026-07-05) as the space kept growing. **Added 20 tools** (all verified
in-scope, active, ≥50★): openwork, CodexMonitor, Nimbalyst, jean, proliferate (Desktop);
herdr, toad, claude_code_bridge, dmux, claw-orchestrator, tmux-ide, h5i, mngr, Pane, lalph
(Terminal); clideck (Web); sandbox-agent (Cloud); agent-flow, agent-sessions, agenttrace
(Session viewers). **Promoted Symphony** (`openai/symphony`, ~25.8k★) from Related to Cloud.
**Corrected Agent Orchestrator**: `ComposioHQ/agent-orchestrator` now redirects to
`AgentWrapper/agent-orchestrator` (same project, renamed; license now Apache-2.0) — entry updated.
**Flagged opcode** ⚠️ (no commits since 2025-10).

### Considered but skipped (2026-07)
- **In-scope unconfirmed / vague** (high stars, but couldn't verify they wrap external CLIs vs run
  their own agent, or lacked a clear description): `AndyMik90/Aperant` (~14k), `AutoMaker-Org/automaker`
  (~3.2k), `NeuralNomadsAI/CodeNomad` (~2k), `the-open-engine/zeroshot` (~1.6k), `jayminwest/warren`
  (~108, "custom agents"). Revisit with per-repo verification.
- **Name collision**: `mixpeek/amux` (~280★) skipped — clashes with the listed `andyrewlee/amux`.
- **Below the bar / marginal** (noted for a future round): `VisionForge-OU/foreman`, `redevops-io/sidekick`,
  `Ivy-Interactive/Ivy-Tendril`, `oxgeneral/ORCH`, `sortie-ai/sortie`, `vdaubry/bottega`,
  `modimihir07/agentic-os`, `relaydeck/relaydeck`, `doordash-oss/agentic-orchestrator`,
  `dmae97/open-multi-agent-kit`, `ikamensh/kodo`, `amirfish1/claude-command-center`, `monkilabs/opencastle`.

## 2026-07 second pass — comprehensive expansion (~39 added)

A broader three-angle discovery sweep (GitHub, directories/HN/PH, category-focused) surfaced
far more of the (fast-growing) space. Added ~39 verified in-scope tools and a **new "Mobile &
remote-control clients" section** (Happy ~22.6k★, Claude Code UI ~12.6k, VibeTunnel ~4.6k, takopi).
Highlights added: CodeLayer/HumanLayer (~11k), ralph-claude-code (~9.5k), Omnigent (~7.2k),
Mission Control (~5.7k), Aperant (~14.4k), automaker, CodeNomad, Helmor, Agor, HolyClaude,
Agency Orchestrator, CAO (AWS Labs), multi-agent-shogun, claude_code_agent_farm, Citadel,
zeroshot, babysitter, and the Neovim/Emacs cluster (claudecode.nvim, claude-code.nvim,
claude-code-ide.el, agent-shell). Closed-source cloud: **Tembo, Niteshift, Duet**. **claude-flow**
(~64k★) placed in Related (swarm framework, not a turnkey client). **Omnara** moved to Archived
(repo archived). **Agent Orchestrator** confirmed = `AgentWrapper/agent-orchestrator`
(`ComposioHQ/agent-orchestrator` redirects to it — same project, not a duplicate).

### Skipped / deferred (2026-07 second pass)
- **Name collisions**: `mixpeek/amux` (clashes with `andyrewlee/amux`).
- **Own agent / generic framework (out of scope)**: `1jehuang/jcode`, `stagewise-io/stagewise`,
  `collaborator-ai/collab-public`, `0-AI-UG/cate`, `ariana-dot-dev/ariana`, `Runfusion/Fusion`,
  `thesongzhu/Friday`, `CompanyHelm/companyhelm`, `mozilla-ai/otari`, `mathomhaus/guild`, Pochi.
- **Support tooling, not agent runners**: `golbin/gw`, `rohansx/workz`, `clash-sh/clash`,
  `ethanhq/cc-fleet`, `sahithvibudhi/vibe-tree`, `aidenybai/ghast`.
- **Ralph-loop family** (added the top 2; others noted): `mikeyobrien/ralph-orchestrator`,
  `subsy/ralph-tui`, `mikehostetler/wreckit`, `looptroop-ai/LoopTroop`.
- **Below ~50★ or marginal, revisit**: `sortie-ai/sortie` (~103), `amirfish1/claude-command-center`
  (~93), `oxgeneral/ORCH` (~92), `nutthouse/tutti` (~93), `ikamensh/kodo` (~116),
  `monkilabs/opencastle` (~56), `jarredkenny/jmux`, `frenchie4111/harness`, `ouijit/ouijit`,
  `hueyexe/opencode-ensemble`, `leodavinci1/kanbots`, `aannoo/hcom`, plus <50★:
  `ArthurDEV44/paneflow`, `usemozzie/mozzie`, `DanWahlin/ai-agent-board`.
- **Closed-source, notability unverified**: Commander AI, atrium, Scape, Codelegate, Medusa,
  Smith, KingCoding, Invoker, Hermes (contextstudios), PATAPIM (curated-directory listed but
  weaker independent signal), Agent 37.

## 2026-07-17 refresh — latest-info pass

Star/status refresh over all badged repos + a targeted discovery sweep for tools created or
newly-trending in the late-June→mid-July 2026 window.

- **Status change**: `21st-dev/1code` is now **archived** → moved Desktop → Archived & notable
  (grey badge, "repo archived"), matching Crystal/Terragon/Omnara. `omnara-ai/omnara` re-confirmed
  archived (already in Archived). `winfunc/opcode` still ⚠️ (no commits since 2025-10).
- **Added 8** verified in-scope, active, ≥50★ tools (license/platform read from GitHub API):
  - Desktop: **codeg** (`xintaofei/codeg`, ~2.1k★, Apache-2.0 — aggregates Claude Code/Codex/OpenCode/Pi/Grok Build sessions).
  - Terminal: **OpenSwarm** (`unohee/OpenSwarm`, ~819★, MIT — Claude Code CLI dev-team pipeline; `Intrect-io/OpenSwarm` redirects here),
    **hcom** (`aannoo/hcom`, ~384★, MIT), **codex-orchestrator** (`kingbootoshi/codex-orchestrator`, ~325★, MIT — tmux/Codex),
    **opencode-ensemble** (`hueyexe/opencode-ensemble`, ~169★, MIT), **kodo** (`ikamensh/kodo`, ~116★, MIT),
    **jmux** (`jarredkenny/jmux`, ~72★, AGPL-3.0 — tmux sidebar).
  - Web & self-hosted: **kanbots** (`leodavinci1/kanbots`, ~538★, MIT — kanban, each task a Claude Code/Codex agent).
- **Deferred candidates that crossed ~50★ but held back this pass** (generic/thin descriptions,
  stale, or category unclear — revisit with per-repo verification): `oxgeneral/ORCH` (~91),
  `frenchie4111/harness` (~84), `sortie-ai/sortie` (~106, cloud vs CLI unclear), `nutthouse/tutti`
  (~100, last push 2026-05-05), `monkilabs/opencastle` (~57, last push 2026-05-18),
  `ouijit/ouijit` (~121, AGPL — worktree task-manager, GUI category unclear).
  Still <50★: `usemozzie/mozzie` (48), `DanWahlin/ai-agent-board` (41), `ArthurDEV44/paneflow` (35).
- **Newly-created but held back**: `100yenadmin/Lossless-Codex-Orchestrator-LCO` (~51★, created
  2026-06-28) — genuinely new but borderline (session-recall/approval-gate heavy). Revisit if it grows.
- **Confirmed out of scope / not new**: `iOfficeAI/AionUi` (~30k, created Aug 2025, not new),
  `farion1231/cc-switch` (~118k, provider/config switcher not a runner), `PROrunner926/copilot-cache-scout`
  (cost benchmark), `cpatterson71/agentrooms` (fork of listed `baryhuang/claude-code-by-agents`),
  AgentsRoom (no public repo).

## 2026-07-26 refresh — July-created delta

Incremental discovery scoped to repos **created in July 2026** and not already listed. All
additions verified via GitHub API (exists, not archived, stars, license, created/pushed dates).

- **Added 12** in-scope, active tools:
  - Desktop: **BossConsole** (`risa-labs-inc/BossConsole`, ~189★, Apache-2.0 — JVM operator's console for Claude Code/Codex/Gemini/OpenCode).
  - Terminal: **ringer** (`NateBJones-Projects/ringer`, ~182★, custom license — `codex exec` swarm + web HUD),
    **gridbash** (`jasonsuhari/gridbash`, ~139★, MIT — 100-pane terminal grid),
    **claude-lane-stack** (`VKirill/claude-lane-stack`, ~124★, MIT — PM→AGY/Grok/Codex lanes, auto-merge),
    **ccmux** (`epilande/ccmux`, ~99★, MIT — tmux agent-pane tracker),
    **outsourcerer** (`alexgreensh/outsourcerer`, ~85★, custom license — delegate to cheaper harnesses),
    **ultracodex** (`YuanpingSong/ultracodex`, ~62★, Apache-2.0 — Claude-Code workflow scripts on Codex CLI),
    **sigbound** (`surya-koritala/sigbound`, ~51★, Apache-2.0 — parallel worktrees, test-gated auto-merge, BYO model).
  - Web & self-hosted: **pi-dispatch** (`edgehero/pi-dispatch`, ~77★, MIT — pi-agent as a triggered service),
    **fox-ai-roundtable** (`PeterPanSwift/fox-ai-roundtable`, ~75★, no license — one prompt → 3 CLIs).
  - Session viewers & companion: **recensa** (`S40911120/recensa`, ~65★, MIT — Claude Code transcript viewer),
    **unsnooze** (`saaranshM/unsnooze`, ~60★, MIT — auto-resume limit-stopped agent sessions).
- **Held back — Claude Code skill/plugin orchestrators** (they orchestrate external agent CLIs but
  ship as a CC skill/plugin, not a standalone app/CLI — a category the list has deliberately kept out,
  same as env/profile packs → Related › Adjacent tooling if ever added): `0xwilliamortiz/agents-council`
  (~111), `markfulton/claude-antigravity-agents` (~107), `olsenbrands/fable-foreman` (~90),
  `tomascupr/sous-chef` (~67), `cathrynlavery/codex-build` (~65), `jvogan/a-fable-of-codexes` (~43),
  `joeseesun/qiaomu-model-cli` (~40).
- **Held back — under ~50★ or niche** (revisit if they grow): `omergocmen/CrewCtl` (48),
  `04mg/caw` (48, web multiplexer — novel), `scp3500/pi-manager` (46), `ardhaecosystem/RUDR9` (41, profile pack).
- **Verified out of scope** (Claude-only config/subagent packs, plan visualizers, memory/log/benchmark/security
  tools — no external agent wrapped): `Nanako0129/pilotfish` (~540, CC-subagent config),
  `PromptPartner/agentsmith` (~255, prompt-rules harness), `OthmanAdi/plandeck` (~62, "no AI" YAML kanban),
  `Miguok/fable-harness` (~196), `per-simmons/fable-orchestration`, `ebowman/domestique`, and assorted
  memory/proxy/benchmark/security-agent repos.

## 2026-07-26 curation — scope/freshness tightening

Quality pass ahead of a future `sindresorhus/awesome` submission (which weighs curation over
breadth). Four entries moved out of the main platform sections:

- **opcode** (`winfunc/opcode`) — Desktop → **Archived**. No commits since 2025-10 (was ⚠️-flagged);
  a stale tool in a primary section is misleading. Badge greyed, kept for historical reference.
- **CodeLayer / HumanLayer** (`humanlayer/humanlayer`) — Desktop → **Related › frameworks & infra**.
  The repo/badge is the HumanLayer human-in-the-loop *framework* monorepo (star count reflects the
  framework, not the CodeLayer app); more infrastructure than a standalone client.
- **mux** (`coder/mux`) — Desktop → **Related › agents that double as desktop apps**. Drives its own
  agent loop rather than orchestrating external agent CLIs.
- **Symphony** (`openai/symphony`) — Cloud → **Related › frameworks & infra**. A spec + Elixir
  reference implementation, not a turnkey client (same treatment as claude-flow).

Deferred (not done this pass): raising the ~50★ curation bar to ~100★ to further tighten the list —
revisit when preparing the actual mother-list submission. Note on that submission: it requires the
repo's main README to pass `awesome-lint`, which forbids per-entry badges and the `- [name](url) - desc.`
format — i.e. converting away from the star-badge / star-ranked design. Deferred until the list has
real traction; grow via announcement channels (Show HN / Zenn / X / Reddit) first.

## 2026-11-07 refresh — full audit after a 3.5-month gap

All badged repos re-read through the GitHub GraphQL API; non-GitHub links re-fetched. Discovery ran
24 GitHub searches (repos created since 2026-03, ≥150★) and each candidate's README was read.

- **Removed — repo gone (404)**: `AgentsMesh/AgentsMesh` (site also 404), `joewinke/jat` (site also
  down), `wandb/catnip` (catnip.run is an empty shell, no replacement repo found).
- **Removed — pivoted**: **Duet** (`duet.so` now redirects to Bento, an "every kind of AI"
  subscription, not a Claude Code server).
- **Removed — below the bar**: `surya-koritala/sigbound` (~51★ at listing, 38★ now).
- **De-duplicated**: `bfly123/claude_code_bridge` turned out to redirect to `SeemSeam/claude_codex_bridge`,
  already listed as "Claude Codex Bridge"; the old entry was dropped.
- **Product renames**: Superset → **Paradev** (`ParadevAI/Paradev`; LICENSE.md is now MIT, so 🟡→🔓,
  README states macOS + experimental Linux), Agent Orchestrator → **Orchestrator**
  (`OrchestratorInc/agent-orchestrator`, per PR #20), claude-flow → **Ruflo** (`ruvnet/ruflo`),
  mux → **Xum** (`coder/xum`).
- **Repo moves**: bernstein, Pane, Agent of Empires, herdr, OpenSwarm, codeg, sandbox-agent
  (now the `rivet-dev/agents` monorepo, so its badge covers more than sandbox-agent), OpenCode,
  Goose, Pi (`earendil-works/pi`; the old `parallel-web/pi` link was dead).
- **License fixes**: herdr → Apache-2.0 (🟡→🔓), Kanban Code → Apache-2.0, both confirmed in their
  READMEs. Warp kept as `MIT/AGPLv3` (API reports only AGPL). NOASSERTION rows were not re-read.
- **Description refresh**: herdr now describes itself as an agent runtime with a client ecosystem
  (Ovis, Collie, Heeler, Roamgate), so its entry was rewritten from its README.
- **Link fixes**: emdash → emdash.com, unsnooze → unsnooze.dev; automaker.app (404) and 1code.dev
  (redirect) now point at their repos.
- **⚠️ policy**: now applied by rule: no default-branch commit for **180+ days**, primary sections
  only. Applied to 8: claude-code-plus, claude-code.nvim, ralphy, antfarm, FleetCode, CodexMonitor,
  opengoat, constellagent. Moving to Archived stays reserved for repos actually archived.
- **Added 32** (active, in scope, ≥250★ unless noted): Orkas, nodeterm, Lody, Alethe, PandaCode, Vicoa, TasteCode, Runner, diri, Hermes IDE, Shipyard, Monet, Termio, agent-manager, Martty, Cezar, omg.dev, MulmoTerminal, Grasp, Zozo, Remodex, Nexting, DS Harness Remote, Ovis, Collie, Heeler, Roamgate, Clawd on Desk, abtop, zoetrope, Agenttrail, tmux-agent-sidebar; plus **Sandcastle** under
  Related › frameworks (an SDK). From the queue: Orkas (PR #5), agent-manager (PR #15, badge uses the
  new `wainmann` owner), MulmoTerminal (PR #12), Martty (issue #9, ~81★), Zozo (issue #17,
  closed-source, site read).
- **Held back from PRs/issues**: Kortix (PR #19 — builds its own agents on Pi; no external coding-agent
  CLI in its README, out of scope), Layerbase Workspaces (PR #13 — hosted Ubuntu box with a session
  list, no dispatch or orchestration; infrastructure), under ~50★: OpenCode Android (PR #16, 32),
  Superagent (PR #11, 36), Sillage (PR #10, 11), PinkCollab (PR #14, 10), Kronos (PR #7, 4 and stale),
  Conduit Bridge (issue #18, 0).
- **Held back from discovery**: `NanmiCoder/cc-haha` (~15k, source-available; ships its own runtime
  under `src/`, provenance unverified), `savannahfeder/agentbox` (name clash with listed
  `madarco/agentbox`, same call as `mixpeek/amux`), `lanes-sh/app` (no source in repo),
  `eliasstravik/shepherdr` (herdr plugin), `amplifthq/openmeld` (hosted collaboration, own agent).
  Own agent / other category: `Gentleman-Programming/gentle-shell`, `omnirush-ai/omnirush-gui`,
  `getkimchi/kimchi`, `yyjeqhc/webcodex` (MCP tool runtime).
- **Search limit**: discovery covers repos created since March 2026 with ≥150★; the long tail between
  ~50★ and ~250★ was only partly reviewed.

## 2026-11-08 — description refresh

The 2026-11-07 pass re-checked repos, licenses and stars but not what each tool now does, and many
descriptions were still June–July wording (e.g. T3 Code listed as a 4-agent web control plane after
it shipped desktop/mobile apps, per-thread worktrees, a terminal, a browser panel and a PR view).
Every entry was re-read against its current README/LICENSE (closed-source: its site).

- **Rewritten: 115 of 162 entries** (description, platforms, agent count, MCP/ACP tags), EN + JA.
- **T3 Code** moved Web → Desktop & multi-platform (desktop, web, iOS and Android apps).
- **Marker/license changes**: Paseo (Apache-2.0) and openwork (MIT outside `ee/`) 🟡→🔓; DS Harness
  Remote (now MIT) 🟡→🔓; kanna (MIT text excluding named parties) 🔓→🟡; Agent Viewer (no LICENSE
  file) → `no license` 🟡; Multica tagged `Apache-2.0 (mod.)`, source-available.
- **Removed**: `h5i-dev/h5i` — pivoted to a Lean 4 Rust web framework.
- **Moved to Archived**: automaker — its LICENSE now states it is no longer maintained.
- **Archived notes updated**: Omnara (repo un-archived and now a different product: a managed agent
  platform), opcode (commits resumed 2026-09/11, still no release since v0.2.0).
- **Kept with a note, scope drifting**: Vibe Kanban (sunset by Bloop, community-maintained),
  CodePilot (mostly its own general agent, Claude Code optional), BossConsole (built around its own
  agent), Orkas (own agent team plus external CLIs), OpenSwarm (CI/CD gate, external CLIs optional),
  Agency Orchestrator (role library, coding CLIs one backend). Revisit at the next pass.

## 2026-11-08 — full re-curation (discovery + pruning)

The 11-07 pass only searched repos created since 2026-03 with ≥150★ and pruned only gone/archived
repos. This pass widened both sides.

**Pruning rules (now in the Legend and CONTRIBUTING.md)**
- No default-branch commit in the last 90 days → removed, or moved to Archived if ≥2,000★.
  Archived: CodexMonitor, Aperant, toad, VibeTunnel, ralphy, Antfarm, claude-code.nvim (+ automaker).
  Removed (18): opensessions, fox-ai-roundtable, recensa, OpenKanban, foreman, takopi,
  claude-code-by-agents, FleetCode, Helmor, Agent Viewer, AgentPipe, codex-orchestrator, kanbots,
  OpenGoat, Constellagent, Claude Code Plus, Aizen, multi-agent-shogun.
- Curation bar raised ~50★ → ~100★ (exception: under ~3 months old and actively developed).
  Removed: ultracodex, dux, jmux. Kept: Martty (created 2026-08, very active).
- ⚠️ now means ≤3 default-branch commits in 90 days (was: 180 days without a commit).
- Scope drift → Related › agents that double as apps: CodePilot, BossConsole, Orkas, OpenSwarm,
  Agency Orchestrator (each now centred on its own agent).

**Discovery**
- GitHub: 126 searches (100 keyword queries over name/description/README + 25 topics), no
  creation-date limit, ≥100★, pushed since 2026-08-10 → ~5,200 unlisted repos, keyword-filtered to
  202 for review.
- Web: two research agents (English: HN Show HN, Product Hunt, roundups, directories, other awesome
  lists, closed-source products; CJK: Chinese/Japanese/Korean GitHub queries and community sites)
  → 273 repo candidates + 23 closed-source products.
- Every candidate's README was read (closed-source: site + independent coverage) and checked for
  ≥100★, ≥4 commits since 2026-08-10, not fork/archived, standalone client of separate agents.
- **Added 283 repos + 6 closed-source** (JetBrains Air, GitHub Agent HQ, Xcode, Twill, Replicas,
  Zenflow). New Related block **First-party agent apps** (Codex app, Claude Code desktop, Cursor
  Agents Window, Antigravity, Ona). Coding-agent line gained DeepSeek Harness, Grok Build,
  Antigravity CLI, Qwen Code, Kimi Code.
- **Rejected for distinctness/scope** (not exhaustive): DeepSeek Harness redistributions/launchers
  that bundle the official web UI (anywhere-labs/dsh-desktop, dsh-tauri/deepseek-harness-desktop,
  ningbainb, myYangyunfan, vibeinging, chokwinlee, MichengAI, yyh-001/DSH-X, MarcoG-h/DSH-Launcher,
  cocode-agency/cocode) and on-phone redistributions (Soodok, dphmoblie); DSH plugins (dsh-pocket,
  dsh-sev, dsh-web); API proxies/trace wrappers (claude-tap, cc-viewer); generic routers/assistants
  (RabiRoute, Dodaios); installers/switchers (terminal-jarvis, cc-switch); worktree helpers
  (agent-worktree); possibly discontinued or stale (herdrm, session-kit, hive). First-party agents
  themselves (Kiro, Jules, Devin) left out. Per-candidate verdicts are in the pass's scratch files.
- **Known limits**: the keyword filter on the 5,200-repo GitHub pool can miss tools whose
  description doesn't name an agent; Reddit and X were not swept; star counts of some new CJK repos
  rose very fast and were not audited for star inflation.

## 2026-11-17 refresh — second discovery + pruning pass

Same rules as 11-08 (90-day activity, ~100★ bar, ⚠️ = ≤3 commits in 90 days). All entries re-audited
via GraphQL (stars, archive/fork state, default-branch commits since 2026-08-19).

- **Removed (no default-branch commit in 90 days, <2,000★)**: Bivor, WeChat ACP, dmux.
- **Removed (scope)**: Martty (under 100★). Reason written down afterwards, not at removal time; checked 2026-11-25: its README calls it a DSH-first TUI that can also connect to other ACP agents.
- **Renamed**: Cetus `drewnekota/cetus` → `william-jin-cmu/cetus`.
- **⚠️ reset** to the 11 entries at ≤3 commits/90d: AgentHub (jamesrochabrun), Claude Squad,
  Cline (Kanban), DevThrottle, Dorothy, MioIsland, OpenCovibe, Routa, claude-code-ide.el,
  claude_code_agent_farm, lalph.
- **Discovery**: resumable GitHub keyword/topic harvest plus web search; 92 candidates read against
  their READMEs by verify agents. **Added 74**:
  - Desktop (28): Ekko Studio, Cindy, bb, Clowder AI, Sheprd, Kero, openteams, Timon, Intent, Tucano,
    Codex Bridge, Up.computer, Conduit, Pi GPUI, Gold Band, Threadbear, Antumi, Workbench, Ness, Mokusei,
    touri, xMatrix, Friday, Codealong, Obeya, iCode Workbench, Unstoppable Code, BAND for Developers (closed source).
  - Terminal (12): LoopX, Agent Autoloop, gnhf, tty7, Luvus, wmux (amirlehmam), tsk, numbrone, Imbo, troupe,
    nsq (NeuroSquad), chord.
  - IDE (1): FluxCode.
  - Web (11): It's a Plan, agentes.chat, SoduWork, PandaDOS, Hive, Bosun, Harness Maxxing, wicked-studio,
    PI WEB (Gang-of-Beads), Cocogem, AgentForeman.
  - Cloud (3): AgentConnect, ABCA, pi pod.
  - Mobile (7): Switch, Pi-Remote, Pairfob, cccodroid, OpenCode Mobile (beppe2880), pi-phone, pi-durable telegram.
  - Session viewers (12): Kanzo, Obelisk, herdr-annotate, Capri, Bailong Desktop Pet, Irrlicht, ChatVault,
    Rhizome, agent-board, Flockbook, Muster, Cubicle Crew.
  - Entries under 100★ were all created after 2026-08-17 and have at least 30 commits, so they fall under the new-and-active exception.
- **Related › adjacent tooling**: Worktrunk (git worktree CLI for parallel agent work, not an agent manager; listed under Related).
- **Rejected** (partial list: only candidates dropped after a positive README check are recorded here):
  - claude-tap: an API proxy.
  - Harp, Wu, GOAT: hard forks of Warp, Zed and T3 Code.
  - herdrm: possibly discontinued. herdr-radar: in maintenance mode.
  - RabiRoute, Dodaios: rejected before.
  - Open Design, SOMA, Eleven: apps for a single domain (design, CAD, reverse engineering), not agent clients.
  - Kun: its own agent runtime.
  - Open Managed Agents: a managed-agent platform.
  - Claudepot: built around account switching.
  - agent-speed: a token-speed and cost gauge (corrected 2026-11-25; first recorded as a benchmark without being checked).
  - session-migrate: a transcript converter.
  - OpenMicro: a game-controller input device.

## 2026-11-21 refresh — four-day delta

Same rules as 11-08/11-17. Audit window for activity and ⚠️: default-branch commits since 2026-08-23.

- **Removed (repo deleted, 404)**: proliferate, DevThrottle.
- **Removed (no default-branch commit in 90 days, <2,000★)**: AgentHub (jamesrochabrun), Clarc, Pilot Harness, open-tag.
- **Renamed**:
  - Mokusei → Chief (`hupao-creator/Chief`); its description was refreshed.
  - Claude Code History Viewer → Omnilogue (`jhlee0409/omnilogue`).
  - Lody iOS repo moved to `LodyAI/lody-ios`.
- **Updated**:
  - Conductor: recorded as shutting down, from news reports only. **Wrong when published:** Conductor's 0.94.2 changelog (2026-11-13) had already reversed the shutdown. Corrected 2026-11-25.
  - Frink: frink.dev returns 402, so the entry links to the GitHub repo.
- **⚠️ reset** to the 13 entries with ≤3 commits in 90 days. Newly flagged: Agent Control Center, Agyn, Claude Control, DSH Remote Web Gateway, Nexting. Cleared: claude-code-ide.el.
- **Discovery**:
  - GitHub search: 75 keyword and topic queries returned 1,757 repos. A regex filter, which also dropped any description containing words such as "model" or "usage", left 234; about 65 of those were picked by eye from truncated descriptions, and community submissions were added. (Corrected 2026-11-25; first recorded as a filter leaving 69.)
  - Web search: Show HN, andyrewlee/awesome-agent-orchestrators and other awesome lists gave 124 more candidates.
  - Verify agents read the README of every candidate that passed the bar: ≥100★ with >3 commits in 90 days (this commit floor was not a list rule and is dropped from 2026-11-25), or created after 2026-08-21 with ≥50★ and ≥30 commits.
- **Added 46**:
  - Desktop (17): ThinkTerm, EnsoCode, Helicon, Farcaster, Termilly, Munder Difflin, Beluga, TOKENICODE,
    TaroBird, Agentaps, Kybern, Prometeu, Muxflow (PR #27), CodeDen, Claude Web, Novadeck, Herdr app.
  - Terminal (5): Axel, broco, ELU, Overseer, pi-cowboy.
  - IDE (1): opencode.nvim (sudo-tee).
  - Web (4): Herdr World, Chief of Staff, Pi Dash, vibepanel.
  - Cloud (1): monoid.
  - Mobile (9): OpenCode Mobile (Eslamasabry), BrewPing, Mobile Codex, RexPocket, Doriterm, Termish, Horus,
    Telegram Agents for Herdr, OpenCode Android (Dajeovv, PR #16).
  - Session viewers (9): Code-Codex, Agent Notifications, Claude Code Filetree, claude-share, Project Sentinel,
    Möbius, whatsmyagentdoing, dotpals, AgentMon Live.
- **Rejected**:
  - Built around their own agent: eigent, nautilo, orbs.
  - Not a client:
    - buddy-android: a phone-automation assistant.
    - claude-show-your-work: renders the agent's output.
    - better-harness: a skill pack.
    - cc-remote: an ACP adapter.
  - Forks or derivatives of listed tools:
    - agent-duel: a hard fork of Paseo.
    - planrelay: Plannotator with its history copied in.
    - Dev-Labs: a fork of Munder Difflin.
  - First-party and not yet public: anomalyco/opencode-android (internal Play testing, no license).
  - herdr-core: covered by the herdr entry.
  - Previously rejected: Dodaios.
  - Closed-source tools found only through Show HN or Product Hunt, with no traction signal yet, were deferred. These include Thrum, CodeConnect, Halyard, Clawdline, Cosyra, Skep and the Mac notch apps.
- **Community submissions on hold** for the ~100★ bar or until public release:
  - Anywhere (PR #29, 19★)
  - Velion (PR #26, closed beta)
  - Open Agent API (#28)
  - Conduit Bridge (#18)
  - Mons (#23)
  - Kronos, Sillage, Superagent, PinkCollab, Layerbase, Kortix (earlier PRs)

## 2026-11-25 refresh — wider search, corrections

Rules unchanged. Activity window: default-branch commits since 2026-08-27.

- **Corrections to earlier passes**: Conductor (above), the 11-17 and 11-21 notes (above), and golutra and agent-launcher, which 11-21 skipped under a commit floor that is not a list rule.
- **Removed**: OpenCovibe (no default-branch commit in 90 days, <2,000★).
- **⚠️ newly flagged among existing entries**: Akari, babysitter, OpenCode Chat Bridge. Added with ⚠️: ATM (Agent Team Manager), Canopy, Claude Trace Replay, Codbash, Continuous Claude, Kibitz, Manaflow, My Virtual Office, ORCH, Ralph Loop (PageAI), SuperHQ, Vibe Island, Zacp, ccboard, claude-duet, golutra, hatice, lark-channel-bridge, sidekick.nvim, tgterm.
- **Updated from vendor pages**: Conductor, JetBrains Air (also inside JetBrains IDEs from 2026.3), Yume (paid, free demo), Codex app (Linux), Claude Code desktop (Linux beta).
- **Discovery**: 164 GitHub queries, split by star range so none was truncated: 8,013 repos, 7,559 unlisted including web finds and submissions. 6,727 met the bar (≥100★ with at least one commit in 90 days, or created since 2026-08-25 with ≥50★ and ≥30 commits).
  1. A keep-only keyword filter (agent term and client term) left 4,263; 60 of the 2,464 dropped were sampled, with no clear client among them and about 4 undecidable from the description.
  2. Agents read all 4,263 descriptions (cut at about 190 characters): 1,051 kept. 63 share a name with something in this document and skipped step 3.
  3. Agents read README openings for 988: 225 core, 525 edge, 238 out.
  4. Agents checked 293 (the 225, the 63, and re-checks/submissions): 211 add, 49 edge, 33 reject. Long READMEs were read in part; nothing was installed or run.
- **Added 200**:
  - Desktop (69): Cate, Goodboy, CLI-Manager, Pi Agent Desktop (DLYZZT), Coffee CLI, Open Space, Motive, golutra, OpenPi, Frame, Lanes, Orgtree, myco, 20x, Reviu, Agentbox (savannahfeder), Claude Overlay, AgentKib, Dash, OMP Studio, Pi-Harness, FanBox, Paneflow, Deskfolk, Gui, ATM (Agent Team Manager), Tessera, kooky, Agents Pixel Dungeon, Otto, Dray, Ouijit, Void, GraphCode, TUICommander, Vibex, Mr. Mak Workspace, Panes, Flare, Grix, AgentCraft, Coppice, Jaz, ThinkRail, Canopy, Kettu, FreeBuddy, Ordinus, ORG2, chartr, Kuvo Code, Ship Studio, PiCove, SuperHQ, Jarvis × Codex, PlanWeave, Troupe (gnoviawan), MyAgents, Joxo, Sable, Mycelium, RepoPrompt CE, Agent Network, Bloom, Termdock, Tutti, Noddit, fx-ui, AgentsDock.
  - Terminal (25): Pebrel, fractal, cockpit, Claude Code Rust, Overtime, Ralph Orchestrator, herdr-board, oat-agents, Sortie, Unpeel, Continuous Claude, multi-agents, iloom, claudectl, Chief (MiniCodeMonkey), hatice, Looper, ORCH, tmux-agent-status, Squadra, claude-duet, Convoy, baro, Sidecar, Ralph Loop (PageAI).
  - IDE (7): pi-nvim (carderne), Claude Sidebar, Agent Deck (MatsuriMW), sidekick.nvim, Kibitz, Pixel Agents, Claudian.
  - Web (36): CCC (Claude Command Center), Wallfacer, JSM HQ, Sugar, CC-Viewer, SafeClaw, Caw, Chorus, Shepherdr, JARVIS, Firetower, Glowbom OSS, herdr-web, Tabminal, CLI-JAW, amux (mixpeek), PiClaw, Shep, Pithagoras, SuperHive, Agent Office, Agent Swarm, My Virtual Office, Zacp, MADRE, Yep Anywhere, cubefarm, ompweb, Pullboard, pi-web (ygncode), Agent Tower, agentbox (devilcoolyue), CAR (codex-autorunner), PlainBoard, LoopTroop, Myrlin Workbook.
  - Cloud (4): OpenMeld, Manaflow, Mikka, Maity.
  - Mobile (26): tgterm, Antigravity Mobile, PocketShell, OC Remote, Zedra, Kiteline, OpenLens, lark-channel-bridge, TelePi, Antigravity Telegram Suite, OpenCode iOS Client, Herdr Anywhere, Pulsar, Herdr Mobile Relay, herdr-remote, Mimi Remote, Remux, Whip, Riffpad, herdrup, OpenCode Mobile (alvarolorentedev), Hermes Control, Shed, Remote Pi, Porta, Feishu Codex Bridge.
  - Session viewers (33): Poirot, AgentLogs, Herdr HUD, Agent Quest, Sessions Viewer, agent-trace (Siddhant-K-code), Vibe Island, Trajex, Claude Trace Replay, lazyagent, Codex Mate, claude-view, Argus, CC Sessions, Claude Code Log, Ping Island, Opaline, ccboard, AgentHist, cctop (st0012), Codbash, ClawMetry, OpenSync, Codex Local Session Manager, Cubicle, Claude Code Trace, Rounds, agentacct, ccrider, bough, Recall, AgentBro, Memory Forge RS.
- **Where the 200 come from**: none was created after 2026-11-20; 158 predate 2026-08-25 and 42 were created 2026-08-25 to 11-20, so this is mostly a backlog earlier searches missed. Stars at harvest: ≥1,000 24, 500–999 18, 200–499 59, 100–199 81, 50–99 18 (new-and-active exception).
- **Earlier calls reversed (13)**: grown past the bar or only a star deferral (caw, claude-command-center, ORCH, sortie, ouijit, LoopTroop); only a name clash (mixpeek/amux, savannahfeder/agentbox); Ralph-loop family (ralph-orchestrator); product changed or re-read (cate, openmeld, shepherdr); closed product with a releases-only repo, now 🔒 (lanes-sh/app).
- **Held, 11**: low outside participation relative to stars, which the star bar cannot judge: CKang-J/Kith-space, CrommaAI/crommacode, HangYu8123/Pocket-Agent-CLI, JerryZLiu/AgentPlayback, cdervis/Pendant, duckbugio/flock, hoangperry/herminal, hogancv/coordinate-agents, jarvislee90s-dot/tuvis, spaceamoeba-t/tapq, talgent-work/workbench. Stargazer histories were not available, so this is a caution, not a finding.
- **Edge after the full check (49), not listed**: emo-xiaoyu/harness-mix, ethanhq/cc-fleet, github/squad, icesixgod/codex-trajectory, joexk1/JoeBro, KIvanow/sessionly, LumaryLabsLLC/muxin, mikessslxxx/anti-power, modimihir07/agentic-os, nekocode/agent-worktree, nidhi-singh02/agent-router, openma-ai/open-managed-agents, OtoDock/oto-dock, slopus/happy-desktop, tidydesigns/tidy, xiaotonng/pikiloom, zoefix/agent-speed, Dodaios/Dodaios, GaganSD/coding-agent-toolkit, Invariant0x/hornhoof, jayminwest/warren, KunAgent/Kun, openyak/openyak, Rich627/whatsapp-claude-plugin, stephenleo/OpenMicro, Zfinix/eleven, ghorbelhamdi/buddy-android, iamumeransari/claude-show-your-work, iOfficeAI/AionUi, jefferysha0627/agent-office-3d, NanmiCoder/cc-haha, piperhex/remoteai, tugcantopaloglu/openclaw-dashboard, 721AndrewWang/VibeCrew, anomalyco/opencode-android, coder/xum, FankChen/tracecrate, herdrdev/herdr-core, k1p1l0/claude-telegram-supercharged, MatthewZMD/aidermacs, missuo/herdrm, opencraft-app/opencraft, Orkas-AI/Orkas, risa-labs-inc/BossConsole, sevensir888/codex-command-center, svaraborut/work3, vb2250158/RabiRoute, wusterbuilds/habitat-cli, xiaolai/claudepot-app. The 525 edge repos from step 3 were not checked further.
- **Rejected after the full check**: breezewish/CodexPotter (Now ships only Codex skills and an npm install wizard; skill pack); huanchong-99/SoloDawn (Licence states it is a derivative of Vibe Kanban (listed) and CC-Switch); ineedfoundmyway/planrelay (Self-declared Plannotator derivative with copied commit history; no forks or releases); liaohch3/claude-tap (API traffic proxy and trace viewer; previous verdict still holds); MisterBowie/omp-desktop (README says the app is derived from PI-Desktop (vastsa, listed)); olsenbrands/fable-foreman (Claude Code skill pack, not a client); abcwyc/pi-agent-desktop (Self-described fork of agegr/pi-web (listed as Pi Web) that merges its releases; LICENSE is agegr); agentsea/nautilo (Multi-user assistant platform with its own agent, server and creative apps; does not run external coding agents); cathrynlavery/codex-build (Skill/plugin of Markdown and scripts that has Claude Code call codex exec; no client); farion1231/cc-switch (Provider/config switcher for agent CLIs, not a runner; earlier judgement still holds); Gentleman-Programming/gentle-shell (Coding agent itself: distribution of earendil-works/pi carrying its git history and licence); hhdebb/herdr-radar (Fork of qintmb/herdr-icon-agent-ui; Herdr sidebar plugin in declared maintenance mode); komla-dev/komla (Inflated: all 71 forks on one day from zero-follower accounts; sampled five created within 30 minutes); mathomhaus/guild (MCP server for shared memory and task claims; does not launch or display agents); Nanako0129/pilotfish (Claude Code policy plugin: subagent roles and prompts, no client; earlier judgement holds); omnirush-ai/omnirush-gui (Fork of different-ai/openwork (listed): LICENSE is Different AI; requires own account and models); piai-lab/Haros (source-adoptions.json: downstream distribution of Emanuele-web04/synara (listed); no commits since 22 September); simple10/agents-observe (Detached fork: git history continues disler/claude-code-hooks-multi-agent-observability, rewritten since; README says only inspired); agent-launch/agent-launcher (Suspicious: 259 stars with 1 fork, 0 watchers, 3 commits, 153 downloads, one-repo organisation); bushm2092-del/agent-weave (Suspicious: 188 stars, 2 forks, 0 watchers, new owner account; no licence, no releases, quiet since 2026-09-03); dozybot001/Intent (Records Git-linked intent history, not an agent client; 316 stars with 0 forks and 0 watchers); Hoylon/peerbridge-mcp (Suspicious: 239 stars, 2 forks, 0 watchers, 22 downloads, new zero-follower owner; quiet since 2026-09-02); oil-oil/codex (Agent skill with wrapper scripts that call the Codex CLI; not a client); talmetis-labs/aizen (It is a coding agent itself, not a client for external agents); wso2/agent-manager (Generic enterprise Kubernetes platform for deploying agents; does not drive coding-agent CLIs); xhluca/session-migrate (Transcript format converter only; no session viewing or agent control); yyjeqhc/webcodex (MCP tool runtime giving cloud AI clients shell and repository access; does not drive coding agents); AkaraChen/cc-remote (ACP agent adapter that runs Claude Code over SSH for other clients; not a client itself, and no licence); bottomless/agent-duel (README states it is a fork of Paseo (plus vendored OpenCode fork)); Esterfourth/kosmos-agent-platform (Suspicious: six files, no code, hourly workflow fakes commits, README funnels to a download page); jeffreycayao/Dev-Labs (README states it is a fork of Munder Difflin); QoderAI/better-harness (Analysis skill and plugin run inside coding agents to report on workflow; not a client); stagewise-io/stagewise (Agentic IDE with its own built-in coding agent; no external agents managed).
- **Submissions**: MyAgents (#32) added. Held under the star bar or not yet public: lucid (#31), herdr-insights (#33; a usage view in a Pi-extension monorepo), Excellent for Mac (#34; closed, unverified), agy-remote-wecom (#35), and the earlier holds.
- **Not covered**: Reddit (refuses access). X and Product Hunt only in part. 42 web candidates without a repository were not verified.

## 2026-12-02 refresh — one-week delta

Rules unchanged. Activity window: default-branch commits since 2026-09-03.

- **Removed, repo gone (404)**: Poracode (its site still links the missing repo), claude-lane-stack.
- **Removed, no default-branch commit in 90 days, <2,000★**: babysitter (1,948★), CCLens, PocketShell, DSH Remote Web Gateway, Claude Trace Replay, DeepSeek Harness Studio, VibeAround.
- **Moved to Archived**: lark-channel-bridge (2,880★, last commit 2026-08-31).
- **Removed, past the new-tool window and still under 100★**: Farcaster (70), Herdr World (95), Telegram Agents for Herdr (98). All three were added in November under the new-and-active exception, and that exception has now expired for them.
- **Kept although its repo is inactive**: Vibe Island. Its repo holds only issues; the product itself shipped v1.0.57 on 2026-11-27, so its ⚠️ was removed.
- **Renamed**:
  - Whale Isle → Wisle, ADE → DAEX, pi-web-ui → keel.
  - Repo moves only: Friday, Imbo, Codex Remote Bridge.
  - pi Desktop is now shown as "pi Desktop (justhil)", because its name clashed with Pi Desktop.
- **Updated**: Cursor Agents Window → Grok Build Agents Window. Cursor became the Grok Build desktop app on 2026-11-30, per grok.com's own post.
- **⚠️ newly flagged**: 49 Agents IDE, Oh My Subagents, Claude Code for Visual Studio, IM.codes, SafeClaw, Zedra, claude-replay, Poirot, Codex Local Session Manager.
- **Discovery**:
  - GitHub: 91 queries, split by star range, none truncated. Only repos created since 2026-11-18 were searched; older repos were swept on 2026-11-25. This gave 384 repos, of which 197 met the bar. I read all 197 descriptions myself and picked 26 for a README check. The rest were mostly skill packs, apps unrelated to agents, and spam such as "executor"/"machine-id reset" downloads.
  - Web: Show HN (all 1,176 posts in the window), diffs of the awesome lists, Product Hunt and TLDR gave 44 candidates. 3 met the bar.
- **Added 7**: PopAgent, swarmy, VM Bridge, Superharness, MoPilot, Infinitary, Seira.
- **Edge, not listed**: firecrawl/yoji, w01fb0ss/PiBot, stefanoginella/herdr-powertools, plannotator/talkto, nokzon/touchbar-claude, kn0sti/agora-mesh, tarqmamdouh/agent-theater, theexperiencecompany/inflight, aishadiaodeqishui/agy-monitor, svaraborut/work3, pdparchitect/noodle.
- **Rejected**:
  - sherwinvishesh/clara: Suspicious: ~130 of 151 forks within five hours on 12-01 from zero-follower accounts that also fork yggdrasil.
  - Motaghi/yggdrasil: Suspicious: all 13 forks from near-zero-follower accounts in the same fork network as clara; no outside issues.
  - renjiegod/godbot: DSH Web plugin installed with dsh plugin add; runs inside the DeepSeek Harness host.
  - Peteroooooooo/remote-control: Windows remote-desktop tool; its AI part is a skill letting Claude Code/Codex run commands on other PCs.
  - sarthakguptadev/AppuBot: General computer-use assistant (Grok Bot alternative) for apps and marketing tasks, not a coding-agent client.
  - Aenvo/MuseLink: Remote file and command connector for the Muse assistant; does not run or manage coding agents.
  - Sun-0102/AgentCrew: Suspicious: all 23 forks from zero-follower throwaway accounts within five hours; no issues, 0 watchers, one-repo owner.
  - wangbingnan136/agy-max: Antigravity client enhancement plugin derived from WhiteBr1ck/agy-powertools; adds account switcher and proxy; not a client.
  - clara, yggdrasil and AgentCrew were rejected for fork patterns that look bought (many forks within hours, from new zero-follower accounts). This is a caution based on fork timing, not a finding; star histories were not available.
- **Submissions held**:
  - OpenAutark (#38): 44★, under the 50★ floor for new tools.
  - Mobile SSH (#39): closed source, with no usage signal yet.
  - Earlier holds are unchanged.
- **Not covered**: Reddit. Product Hunt daily boards. Web finds without a repo (Pippin, Dash, Thrupage, ExCode, Sully).

## 2026-12-02 — star bar raised to 200

At the owner's request, the bar was raised from about 100★ to 200★, and the exception for new, active tools under 100★ was dropped.

- **Rule now**: a repo needs 200★ or more on its default GitHub repo, checked with live counts on 2026-12-02. Closed-source entries have no star count and are judged as before. Activity rules (90 days, ⚠️) are unchanged.
- **Effect**: 716 → 472 badged entries. 244 were removed, all with fewer than 200★ at the audit. This includes Claude Code Board from Archived (157★), and 6 of the 7 tools added earlier the same day (PopAgent, swarmy, VM Bridge, Superharness, MoPilot, Seira; Infinitary stays). They can come back once they reach 200★.
- **Removed, by section** (stars at the audit):
  - Archived & notable (1): Claude Code Board (157).
  - Cloud & hosted control planes (5): VM Bridge (62), Maity (66), monoid (75), Mikka (90), pi pod (169).
  - Desktop & multi-platform clients (84): Superharness (50), Void (50), Agents Pixel Dungeon (51), Joxo (52), Bloom (55), Sable (55), Frink (61), MoPilot (64), Prometeu (67), Termilly (69), Novadeck (73), Obeya (75), Kuvo Code (77), Codealong (78), Claude Web (81), Unstoppable Code (88), Seira (89), fx-ui (91), touri (93), xMatrix (94), Deskfolk (104), Kybern (104), Claude Overlay (105), Ness (105), Paneflow (105), Coppice (107), PiCove (109), AgentKib (110), VaneHub AI (110), Jaz (111), Canopy (112), Reviu (114), Factory Floor (115), Ordinus (115), CleanCode (116), Splay (116), Agentaps (118), PiCode (118), Helicon (120), Motive (120), Goodboy (121), Jarvis × Codex (121), Muxflow (121), AgentsDock (122), TaskTrooper (123), LeapMux (124), Agent Network (126), Panes (126), Coral (138), Open Space (138), Clodex (139), Friday (139), PiChamber (140), Agetor (142), Otto (144), ATM (Agent Team Manager) (145), DAEX (147), BetterC0de (148), lpm (149), Mycelium (150), CodeDen (152), KanVibe (152), Noddit (152), Cetus (153), Kangentic (155), Yume (155), Grix (158), Workbench (158), Termdock (160), Dray (162), JanusX (164), EnsoCode (165), GraphCode (165), 20x (167), Gold Band (169), FreeBuddy (173), Orbit Pi (176), TUICommander (177), Akari (185), Ouijit (186), CodeWalk (191), Palot (194), omux (194), myco (198).
  - IDE & editor plugins (5): Agent Deck (MatsuriMW) (68), pi-nvim (carderne) (108), Claude Code for Visual Studio (111), FluxCode (133), Claudemacs (179).
  - Mobile & remote-control clients (38): Shed (52), Herdr Anywhere (58), pi-durable telegram (59), OpenCode Android (61), Kiteline (65), Doriterm (69), Pulsar (69), pi-phone (73), CodeRail (74), RexPocket (84), BrewPing (92), Mobile Codex (93), WardenDeck (100), Codex Remote Bridge (101), OpenCode Android Client (102), Agent Control Center (103), Feishu Codex Bridge (109), cccodroid (109), Larkin (113), Riffpad (113), OpenCode Chat Bridge (114), Mimi Remote (116), OpenLens (126), DSH Remote (127), Nexus4CC (134), Hermes Control (136), 5dive (140), Sesori (145), TelePi (147), Pairlet (162), Whip (163), Horus (165), handmux (172), CodexHub (181), OC Remote (186), Pairfob (187), Vibes (195), OpenCode Mobile (Eslamasabry) (198).
  - Session viewers & companion tools (40): Muster (30), Möbius (58), Project Sentinel (59), Cubicle Crew (61), AgentMon Live (62), Cubicle (62), agent-board (63), Flockbook (75), Rhizome (82), dotpals (97), AgentHub (101), Codex Local Session Manager (101), ChatVault (103), Irrlicht (105), ccboard (106), Critty (109), swarmy (111), Recall (112), agent-trace (Siddhant-K-code) (113), AgentHist (119), Argus (121), Codex Trace (124), Trajex (127), claude-view (128), Herdr HUD (133), bough (133), ccrider (138), Claude Control (139), c9watch (139), Rounds (145), cctop (150), agenttrace (159), claude-esp (159), cctop (st0012) (161), agf (164), Vibe Island (165), AgentBro (167), Agent Quest (190), fast-resume (198), lazyagent (198).
  - Terminal & CLI orchestrators (39): nsq (NeuroSquad) (30), chord (62), oat-agents (62), broco (65), pi-cowboy (67), cockpit (69), ELU (74), iloom (111), oly (Open Relay) (111), ReevesAgents (112), CULTURE.DEV (116), Convoy (117), Overseer (120), Thurbox (122), Mjolnir (124), baro (126), FrankenTerm (128), gilvt (128), gridbash (132), lalph (137), Agentic Orchestrator (DoorDash) (138), HAR (138), Séance (139), kodo (140), dot-agent-deck (141), Tellurion (144), troupe (145), Unpeel (146), numbrone (147), Imbo (148), Looper (153), ccswarm (156), amux (169), claude-duet (169), hatice (169), Oh My Subagents (182), ORCH (183), Rove (190), Nori CLI (198).
  - Web & self-hosted dashboards (32): AgentForeman (54), Cocogem (104), OctoAlly (104), Sugar (105), Garcon (108), Caw (112), Wallfacer (115), pi-web (ygncode) (120), tlbx (120), Chief of Staff (123), PI WEB (Gang-of-Beads) (124), Zacp (125), ADHDev (126), MADRE (128), JSM HQ (133), DevChain (139), Open Walnut (143), Grok UI (144), Claude Code Studio (146), Glowbom OSS (162), clideck (162), PopAgent (164), PlainBoard (166), herdr-web (168), wicked-studio (170), Firetower (172), cubefarm (176), BrowserCode (179), LoopTroop (183), CodexBoard (187), SafeClaw (188), Anneal (198).
- **Also updated**: CC Pocket was renamed Sozoro (repo `K9i-0/sozoro`, site sozoro.k9i.app). The README now says it covers Antigravity and Mac as well.
- **Text updated**: the legend and Contributing section of both READMEs, and CONTRIBUTING.md.

## 2026-12-13 refresh — first pass under the 200★ bar

Rules: 200★ or more, no new-tool exception (set 2026-12-02), commits on the default branch since 2026-09-14, ⚠️ for 1–3 commits in that window.

- **Removed**:
  - Claude Code Trace: the repo and its owner's public repos are gone (404).
  - No commits in 90 days, under 2,000★: JARVIS (1,072), Solo Agent (608), Zedra (282), tgterm (226), zoetrope (1,242).
  - Fell under 200★: multi-agents (198).
- **Renamed**: Ovis (`devswha/ovis` → `ovis-sh/ovis`); AntiGem (`Santoshkurmi/antigem` → `antigem/antigem`, site now antigem.github.io).
- **⚠️**:
  - Newly flagged: Tutti, Flare, Lanes, tmux-agent-status, pi.nvim, Agent Kanban, Porta.
  - Cleared: 49 Agents IDE, My Virtual Office, Nexting.
- **Updated from vendor pages, 2026-12-13**:
  - AgentsRoom: its site lists 27 agent CLIs.
  - Tembo: Antigravity runtime, per its changelog of 2026-12-11.
  - Niteshift: now lists Antigravity and Muse Code.
  - Replicas: now lists Gemini and Muse Code.
- **JetBrains Air**: a changelog says "JetBrains Air is also renamed to Air Teams" (2026-11-08). The sentence sits inside an admin-console item, and the product page is still titled "JetBrains Air", so the entry was not renamed.
- **Discovery**:
  - GitHub: the same 91 keyword and topic queries as before, now limited to repos with 200★ or more pushed since 2026-09-14, with no limit on creation date. Each query was split by star range, and none was truncated. This gave 6,608 repos; 6,032 had not been named anywhere in this document or in any earlier README.
    1. A keep-only keyword filter (an agent term plus a client term, minus skill, prompt, proxy and usage words) left 1,424. A sample of 40 of the dropped repos had no client among them.
    2. Agents read all 1,424 descriptions. 63 were marked core and 135 maybe.
    3. Inactive, already listed and under-200★ items were dropped. That left 108, plus 3 web finds and 7 tools removed earlier that are back over the bar.
    4. Verify agents read the README of each of these 118. Long READMEs were read in part, and nothing was installed.
  - Web: Show HN from 2026-12-01 to 12-13 (2,163 posts), diffs of four awesome lists, Product Hunt and vendor changelogs.
- **Back on the list (7)**, each over 200★ again: myco, Rove, PiChamber, Clarc, Anneal, OpenCode Mobile (Eslamasabry), lazyagent. Clarc had been removed on 2026-11-21 for inactivity and is active again.
- **Added 30**:
  - Session viewers (5): Wake, pixtuoid, QuotaView, Pi Session Manager, agit.
  - Desktop (12): Hive (morapelker), Agent Workspace, MacCode, Orbital, Octopus, NeverWrite, Diffity, no_human, Kivio, PR Cockpit, Agent Hub, Morph Code.
  - Terminal (3): Muxy, AgentFlow (agentenv), Attyx.
  - Mobile (4): CodexBridge (Gan-Xing), Multigravity, Clawket, Clauntty.
  - Web (5): Agentboard, AIF Handoff, WebCode, Kenn Forge, Ouroboros.
  - Cloud (1): SuperPlane.
- **Edge, not listed**:
  - ZgDaniel/cc-web: README declares 1.x maintenance mode, points users to successor cc-web-dock (0★); repo has no LICENSE file.
  - sirmalloc/ccstatusline: Claude Code statusline script only; no session control or multi-agent management.
  - agentverse-os/AgentVerse-OS: Broader platform: single-server personal cloud OS with 978-app store; alpha, single-user; agents are one app.
  - TangGee/aiopsterm: Broader ops platform (SSH/bastion, Kubernetes, DB AI); agent session inbox is one feature. 347★ but 2 forks, 0 watchers.
  - click6067-ship-it/token-tv: Hardware desk-clock pixel pets reacting to Claude Code/Codex and usage limits; no way to act on sessions.
  - mitaku/andon: README: personal project, unstable, no support, PRs not accepted; Claude Code workers in Docker cell. All issues by owner.
  - nowledge-co/con-terminal: Terminal emulator with its own built-in AI harness first; coding-agent orchestration via skill and con-cli.
  - entireio/cli: Broader platform: CLI for Entire Git forge (hosting, Trails); session capture is memory/checkpoint feature, not agent control.
  - OpenPetsHQ/openpets: Desktop pet platform; agents only trigger reactions/speech via MCP; cannot approve, reply, or jump to sessions.
  - mainplane-ai/mainplane: Own agent harness first (README: 'comes with its own agent harness'), using Claude/ChatGPT plans; bots across machines.
  - moritzwilksch/diffle: Diff review tool first; agents read/reply to comments via CLI skill; does not run or watch sessions.
  - professorpalmer/Puppetmaster: Durable job runtime agents call over MCP, compared to LangGraph/CrewAI; includes model routing and budgets.
  - CodeAlta/CodeAlta: Own agent harness first (benchmarked vs Claude Code); external Claude Code/Codex/ACP agents are add-ons.
  - plannotator/plannotator-tui: Markdown/diff annotation TUI sending feedback to agents; overlaps listed Plannotator and herdr-annotate (which wraps it).
  - codersauce/red: Vim-style text editor first; Codex/Claude Code agent pane is one feature.
  - AFangTeam/TriBody-Agents: Mostly quota/activity cockpit plus routing rules inside Antigravity; 211★, 0 watchers, one outside issue.
  - i365dev/free4chat: Self-declared personal testbed; 2021 voice-chat repo repurposed into temporary rooms where agents join via MCP/runtime.
  - athasdev/athas: Code editor first (site: 'code editor with AI agents'); own Athas Agent plus 8 ACP agents in AI panel.
  - ai-maker-lab/HachimoDock: ESP32 hardware desk pet plus client; follows agent state, voice drafts only, no approvals; non-commercial licence.
  - Autumn1337/better-statusline: Claude Code status line plugin (context, limits, spend rings, music card); no session control.
  - earayu/Mingle: Chat-app bot persona (general companion) powered by coding-agent CLIs; self-declared early development.
  - ersinkoc/phonebox: Broad Android desk-panel platform (163 widgets); agent sessions and permission answers are one feature.
  - flyl1u/fly-island: General Windows Dynamic Island (chat, music, todos); agent session tracking and approvals are one feature.
  - cafeTechne/antigravity-link-extension: Extension installed inside the Antigravity IDE (plugin inside one agent) serving a phone mirror; 2 commits in 90 days.
  - unstablebuild/rune: General GPU IDE/terminal multiplexer with its own built-in agent; external agents only as terminals.
  - Parcha-ai/agentrun: General agent operations platform (learning, durable runs) atop harnesses; not a coding-workflow client.
  - umputun/revdiff: General git/hg/jj diff TUI usable without agents; agent loop only via Claude Code/Codex/pi plugins (cf. Plannotator).
  - Abilityai/trinity: Company-operations agent platform running business agents on Claude Code/Codex/Gemini; broader platform.
  - iffiX/neutrino: Broad one-click app deployment panel (chatbots, local models, editors) with remote access; agents one category.
  - CronusL-1141/AI-company: MCP/hooks coordination layer inside Claude Code/Codex with dashboard; does not run agents itself.
  - ucsandman/DashClaw: Policy/approval governance layer for agents incl. OpenClaw/Hermes via hooks; not a session client.
  - R44VC0RP/sidetone: Generic webhook-to-iPhone notification service (Hark); agent approvals are one use.
  - 3241288994/AImanager: Skill/MCP layer invoked inside an existing agent plus account/quota manager; no standalone client.
  - AThevon/TokenEater: Primarily a Claude/Codex usage-limit monitor; Agent Watchers overlay (jump to session) is secondary.
  - OpenAgentsInc/openagents: Own embedded coding-agent engine and protocols (Nostr, Bitcoin); 19,757 commits in 90 days.
  - steerlabs/opensteer: Computer-use platform giving agents your browser, desktop apps and phones; coding agents are one use. Builds on T3 Code.
  - anomalyco/opencode-rune: First-party OpenCode desktop client from OpenCode's own maker; belongs with first-party agent apps in Related.
  - lokicorvus/crosspet: Desktop pet mirroring agent state and quotas; README shows no approving, replying or jumping to sessions.
  - dr-jun/claude-statusline: Claude Code statusline script and Claude Code mod showing usage; does not run or control sessions.
  - m1ckc3s/claude-status-bar: Claude Code-only menu-bar status; no approve or reply, per-session focus still 'in progress'. 3 commits in 90 days.
  - ntd4996/agentpet: Desktop pet and menu-bar monitor; README shows state and tokens but no approving, replying or jumping to sessions.
  - spec-kitty/spec-kitty: Spec-driven workflow state and slash commands; running agents is left to a separate spec-kitty-orchestrator package.
  - jamro/tiny-engineer: Physical desk robot that mirrors agent activity; decoration, no control of sessions.
  - catlog22/maestro-flow: Slash-command workflow framework run inside a host CLI (Claude Code by default); no LICENSE file despite MIT badge.
  - zickrian/isle: General notch widget (music, calendar, assistant); Claude Code/Codex permission prompts are one minor feature.
  - JinJieBeWater/herdr-t3: Layout and mods for Herdr App; a plugin inside another client rather than a standalone tool.
  - chuspeeism/dashi-taskboard: Codex-only issue board: Codex works it through a bundled skill; UI injected into the official Codex app via CDP.
  - keli-wen/cospan: Delegation CLI used as plugins/MCP inside host agents; its sidebar exists only inside Antigravity and DeepSeek Harness.
  - psinetron/opencode-visualiser: OpenCode plugin animating agents as pixel-office characters; decoration only, no approve, reply or jump.
  - ZekerTop/ai-cli-complete-notify: Completion and confirmation notifications across channels; cannot approve, reply or jump to sessions.
  - Gentleman-Programming/gentle-shell-gpui: Vendor's own desktop for its own agent (Gentle Shell); treated like opencode-rune.
  - rainnoon/oc-claw: Desktop pet showing agent activity and chat history; no approve, reply or jump; OpenClaw-centred; recent commits are version bumps.
  - TixXin/Fuyu: General desktop island (todos, music, messages, clipboard); agent status and approvals are one of eleven features.
  - FerroxLabs/wayland: Own agent (Fuigo, a Grok Build fork) and general cowork platform first; app partly derived from AionUi.
  - ShawnPana/smux: tmux config plus a pane-bridge CLI and skill; no agent management; last commit 2026-10-05.
  - ctxrs/ctx: Context-engineering CLI: history search, blame, code graph and output trimming for agents; not a client or viewer UI.
  - ihou/DiffCode: Git diff and commit app with a plain built-in terminal; no agent-specific integration.
  - mattabate/life-distributable: Personal-assistant swarm of Claude Code sessions for life goals, not coding; README offers addenda for starring.
  - automagik-si/genie: Mainly an 18-skill workflow pack run inside Claude Code or Codex; CLI dispatch and board are secondary.
  - 0xNyk/lacp: Policy, evidence and memory wrapper around agent CLIs, not a client UI; one commit in 90 days.
  - bubugx/lumo: Held: repo five days old, owner one month old with 0 followers, 237★, 0 watchers; broad workbench.
  - Makson179/Bello: Held: about 50 forks 11-09..11-25, sampled mostly from zero-follower accounts (caution, not a finding).
- **Rejected**:
  - dstrml/wu: Fork of Zed editor (README: 'Wu is a fork of Zed'); agents are built-in editor features.
  - DimoADE/Dimo: Fork of Vibe Kanban (BloopAI/vibe-kanban): first commit README 'VibeUltra, 基于 vibe-kanban fork'; current README omits it.
  - wecode-ai/Wegent: General AI workspace (assistants, inbox, documents); desktop is a DSH-hosted app with own Codex executor.
  - IvenKooLab/desktop-pet: Decorative desktop pet, also a DSH plugin; 300★ with 0 forks, 0 watchers, 0 issues looks inflated.
  - localixai/localix-code: Inflated: stars inherited from rsaryev/talk-codebase (2023 project); history rewritten, one contributor, low downloads.
  - antigem/antigem: Already listed as AntiGem in Mobile & remote-control clients.
  - phoiex/AAAAGENT: General Live2D chat companion with own models and memory; coding agents only a work backend.
  - sno-ai/sno-station: Suspicious: sampled forks from near-zero-follower accounts nearly all created March-April 2026, patterned names, some deleted.
  - allswebtech/hoprig: Suspicious: 41 of 70 forks within three minutes on 2026-12-01, mostly near-zero-follower accounts; single contributor.
  - XixianWasTaken/padpilot: Suspicious: exactly 200 stars with zero forks, watchers, issues or outside contributors; owner's other repos near zero.
  - hi-harness/hi-harness: Turns Codex/Pi/OpenClaw into a proactive personal assistant (Feishu, Gmail follow-ups); not a coding-agent client.
  - phil65/agentpool: Generic YAML agent framework (PydanticAI) and ACP/AG-UI protocol bridge; no client of its own.
  - nishimoto265/Claude-Code-Communication: No real product: self-described demo of tmux scripts and role prompts; untouched since June 2025 except README.
  - AllWorldIT/omp-pilot: Suspicious: 241 stars in two weeks; 11 of 12 forks within 93 minutes from new near-zero-follower accounts.
  - Johnson-Durui/ApexCluster: Suspicious: 15 forks from zero-follower generated-name accounts, 0 watchers, no issues, 336★ in three weeks.
  - ovis-sh/ovis: Already listed as Ovis (Mobile section, same repo); duplicate, not a new entry.
  - agentgeex/agentgeex_core: OpenClaw-first control plane (Claude Code secondary); six forks from zero-follower accounts within two days.
  - agentlas-ai/Agentlas-OS: Agent-package builder and hub run as skills inside Claude Code/Codex hosts; not a coding-agent client.
  - goat-si/goat: Self-declared fork of T3 Code (listed); GOAT 2 rewrite still lifts T3 Code modules and is nightly-only.
- **Star and fork caution**: stargazer lists returned 404 for every repo, so suspicion rests on fork timing, fork accounts, watchers and outside issue authors. Treat it as a caution, not a finding. On that basis, sno-station, hoprig, omp-pilot, padpilot, ApexCluster and agentgeex were rejected, and Bello is held.
- **Submissions**: none meets the bar yet.
  - Octuo (#43) and Tunnet (#41): closed source, with no traction signal yet.
  - OpenAutark (#38): 57★.
  - herdr-insights (#33): 107★.
  - Anywhere (#29): 41★.
  - Sillage (#10): 79★.
  - Earlier holds are unchanged.
- **Not covered**: Reddit, X, Product Hunt daily boards.

## 2026-12-16 refresh — three-day delta

Rules unchanged: 200★, commits on the default branch since 2026-09-17, ⚠️ for 1–3 commits in that window.

- **Removed**:
  - No commits in 90 days, under 2,000★: Nezha (1,901).
  - Under 200★: pitupitu (198) and vibepanel. vibepanel was listed above the bar and now shows 70★, so its count fell sharply. The cause was not checked.
- **Moved to Archived**: abtop (3,915★, last commit 2026-09-14).
- **Renamed**: OpenBot (`nightly-labs/openbot` → `openbot-hub/openbot`).
- **⚠️ newly flagged**: Pullboard, Ivy-Tendril.
- **Back on the list**: ReevesAgents, 239★. It was removed on 2026-12-02 under the 200★ bar. Its repo moved to `EschatiaLabs/reevesagents`, and it now runs 26 CLIs.
- **Discovery**:
  - GitHub: the same 91 queries (200★ or more, pushed since 2026-09-17) gave 6,670 repos, none truncated. 149 were new since the 2026-12-13 harvest and not named before. All were read by hand; only Matter and Lockpaw were clients.
  - Show HN 2026-12-13 to 12-16 (554 posts): the client-like posts were DevBeacon, PiRC, Unc, Myrel, Cubicle (ShakedBraimok), Namo, Nodmate and Tandem. All are under 200★ or have no repo.
- **Held**:
  - Matter (`current/matter`, 215★): a desktop, browser and phone workspace for 10+ agent CLIs and ACP agents. The repo was created on 2026-12-15 and has 1 fork and 0 watchers. This is a caution about adoption signals, not a finding; check again next pass.
- **Edge**: Lockpaw (`sorkila/lockpaw`, 201★). It covers the Mac screen while agents run and glows when one needs you, but it doesn't show or act on sessions.
- **Out**: gravitybox (an Antigravity quota and cost monitor) and ChannelTerm (shared terminals for serial and hardware debugging).
- **Submissions**: no change; none meets the bar.

## 2026-12-18 — submissions processed, two-day delta

At the owner's request, every open PR and issue was resolved. Each got a comment giving the reason, and none was left open.

- **Closed under the 200★ bar**: OpenAutark (#38, 59★), herdr-insights (#33, 109★ for the toolkit repo), lucid (#31, 2★), Anywhere (#29, 45★), PinkCollab (#14, 20★), Superagent (#11, 40★), Sillage (#10, 82★), Kronos (#7, 4★), Conduit Bridge (#18, 0★).
- **Closed, closed source with no verifiable traction yet**:
  - Octuo (#43): in public beta, with one independent article.
  - Tunnet (#41), Mobile SSH (#39), Asyncly (#46), Excellent (#34): no independent coverage or usage signal.
  - Velion (#26): closed beta. Mons (#23): TestFlight beta.
- **Closed as out of scope**:
  - Kortix CompanyOS (#19): runs its own agents.
  - Layerbase Workspaces (#13): hosted servers with no client features.
  - Geonode MCP Server (#37): an MCP server, not a client.
- **Closed as done**: MyAgents (#32), listed since 2026-11-25.
- **Answered**: #47 asked what a closed-source tool needs. Cosyra stays on hold: its 4,000 installs are self-reported, the App Store shows too few ratings for a summary, and no independent coverage was found.
- **Closed-source rule written into CONTRIBUTING.md**: a tool needs a traction signal that can be checked independently: coverage by an independent outlet, a well-known vendor, or public usage figures the store actually displays. Self-reported numbers alone don't qualify, and beta or invite-only products wait for general availability. This is the bar the existing closed-source entries already meet.
- **Earlier closures**: PR #16 (OpenCode Android, 72★) and #27 (Muxflow, 130★) stay closed. Both are under the bar.
- **Audit** (commits since 2026-09-19):
  - Removed for no commits in 90 days: Claude Code Chat (1,087★).
  - Removed for falling to 199★: lazyagent.
  - ⚠️ cleared: IM.codes.
- **Back on the list**: Workbench (`proactive-agent/workbench`, 205★). It was removed on 2026-12-02 under the bar.
- **Discovery**:
  - The 2026-12-16 harvest list was lost with the scratch directory. This pass therefore ran the 91 queries only on repos created since 2026-11-15 with 200★ or more. Older repos that crossed 200★ in the two days since 12-16 may have been missed. Formerly listed tools were re-checked in full.
  - That gave 268 hits, 251 of them unnamed before. All were read by hand.
  - Show HN 2026-12-16 to 12-18 (322 posts): the client-like posts were Remyral, Perch, Varys, PolyAct, Takt, Dockazor and Karea. All are under 200★ or have no repo.
- **Rejected**: Matter (`current/matter`, now 319★). Of the first 27 forks, 26 came from zero-follower accounts, mostly created recently and mostly within an hour on 2026-12-16. Its issues are all from the owner or bots. This is a caution based on fork patterns, not a finding.
- **Held**: Sharkode (`challmy/Sharkode`, 276★). It lets a phone take over Codex or Cursor sessions on a desktop, but the repo was created on 2026-12-17, has 0 watchers and a non-commercial licence. Check again next pass.
- **Out**: KuKu Remote (a general remote desktop) and Skydive-style computer-use agents (freefall, opensky, DeskDive, icode-dive, localdive, open-skydive).

## Out of scope (recorded for reviewers)

Goose, Hermes Desktop/Agent, OpenClaw (general assistants/agents); FleetQ (general DAG
multi-agent platform); AgentTier (Kubernetes agent-sandbox infrastructure); ghast (cmux fork).
