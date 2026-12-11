# Graph Report - claude-token-optimizer  (2026-12-11)

## Corpus Check
- 85 files · ~66,885 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 2 file(s) not represented in the graph (top: (none) 2)

## Summary
- 916 nodes · 1332 edges · 73 communities (61 shown, 12 thin omitted)
- Extraction: 96% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 55 edges (avg confidence: 0.89)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `0c3da592`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- ref_node_fs
- Documentation Maintenance Guide
- Claude Token Optimizer
- init.js
- prune.js
- cli.js
- package.json
- Task Completion: [Task Name]
- audit.js
- Setup Claude Code Documentation for [Nuxt.js Project Name]
- Setup Claude Code Documentation for [NestJS Project Name]
- with
- Quick Start Guide
- Setup Claude Code Documentation for [Angular Project Name]
- Setup Claude Code Documentation for [Laravel Project Name]
- Setup Claude Code Documentation for [Rails Project Name]
- Setup Claude Code Documentation for [Django Project Name]
- test
- Available Examples
- Tasks to Complete
- watch.js
- TASK-04: `.ctorc` shared config file for hook thresholds (issue #23)
- Changelog
- Next.js-Specific Content
- examples/README.md
- Setup Claude Code Documentation for [Express Project Name]
- Setup Claude Code Documentation for [Vue.js Project Name]
- FastAPI-Specific Content
- Go-Specific Content
- Setup Claude Code Documentation for [Spring Boot Project Name]
- Setup Claude Code Documentation for [Svelte Project Name]
- Vue.js-Specific Content
- updates
- Pull Request
- bug_report.md
- Contributor Covenant Code of Conduct
- feature_request.md
- framework_example.md
- install.sh
- compare-installs.sh
- load-ctorc.sh
- [1.0.0] - 2025-11-11
- [2.2.0] — 2026-05-20
- [1.1.0] - 2025-11-11
- [1.2.0] - 2025-11-11
- [1.3.0] - 2025-11-11
- [1.4.0] - 2025-11-11
- [1.5.0] - 2025-11-11
- [2.1.0] — 2026-05-20
- [2.3.3] — 2026-05-20
- [2.3.6] — 2026-05-20
- [2.3.8] — 2026-05-20
- [2.3.9] — 2026-05-20
- Testing with Pinia
- checks.sh
- [2.3.10] — 2026-05-20
- [2.3.12] — 2026-05-20
- [2.3.13] — 2026-05-20
- [2.3.14] — 2026-05-20
- [2.3.1] — 2026-05-20
- [2.3.4] — 2026-05-20
- [2.3.7] — 2026-05-20
- init.sh
- notification-token-display.sh
- post-write-token-diff.sh
- pre-tool-bash-guard.sh
- pre-tool-read-guard.sh
- session-end-token-report.sh
- stop-path-guard.sh
- stop-session-snapshot.sh
- user-prompt-ghost-scanner.sh
- user-prompt-inject-snapshot.sh
- user-prompt-validate-claude-md.sh

## God Nodes (most connected - your core abstractions)
1. `Changelog` - 28 edges
2. `countTokens()` - 19 edges
3. `Setup Claude Code Documentation for [NestJS Project Name]` - 19 edges
4. `Setup Claude Code Documentation for [Nuxt.js Project Name]` - 18 edges
5. `Claude Token Optimizer` - 14 edges
6. `Available Examples` - 14 edges
7. `Setup Claude Code Documentation for [Laravel Project Name]` - 14 edges
8. `run()` - 13 edges
9. `runInit()` - 13 edges
10. `Setup Claude Code Documentation for [Django Project Name]` - 13 edges

## Surprising Connections (you probably didn't know these)
- `Work on this repo` --references--> `run()`  [INFERRED]
  AGENTS.md → src/cli.js
- `Fixed` --references--> `measureCommand()`  [INFERRED]
  CHANGELOG.md → src/commands/measure.js
- `2026-07-07 — implemented (executor)` --references--> `printCompressionReport()`  [INFERRED]
  backlog/TASK-03.md → src/commands/compress.js
- `2026-07-07 — implemented (executor)` --references--> `writeCompressed()`  [INFERRED]
  backlog/TASK-03.md → src/commands/compress.js
- `2026-07-07 — implemented (executor)` --references--> `formatDiffReport()`  [INFERRED]
  backlog/TASK-03.md → src/commands/diff.js

## Import Cycles
- None detected.

## Communities (73 total, 12 thin omitted)

### Community 0 - "ref_node_fs"
Cohesion: 0.08
Nodes (44): Rev log, TASK-01 [compress] — strip HTML comments + SVG placeholders (issue #18), COMPANIONS, companionsCommand(), detectCompanion(), formatCompanions(), isOnPath(), applyCompressionRules() (+36 more)

### Community 1 - "Documentation Maintenance Guide"
Cohesion: 0.04
Nodes (45): After Major Features:, Anti-Patterns (Don't Do This), Archive Immediately:, At End of Every Task:, Critical Errors (Add Immediately):, Decision Tree: Should I Update This Doc?, Documentation Maintenance Guide, ❌ Don't Archive Active References (+37 more)

### Community 2 - "Claude Token Optimizer"
Cohesion: 0.05
Nodes (36): Prompts and exit codes, Use cto in a project, Work on this repo, Adding Framework Examples, CLI Development, Code Style, Contributing to Claude Code Setup, Framework Example Checklist (+28 more)

### Community 3 - "init.js"
Cohesion: 0.12
Nodes (37): appendCtoSections(), buildArchitectureMapMd(), buildClaudeMd(), buildCommonMistakesMd(), buildDocsIndexMd(), buildQuickStartMd(), buildSessionProtocolSection(), getInitDirs() (+29 more)

### Community 4 - "prune.js"
Cohesion: 0.15
Nodes (27): TASK-02 [prune] — `--days <N>` age filter (issue #22), 2026-07-07 — implemented (executor), applyPruneTargets(), buildArchiveContent(), buildArchiveName(), classifyCompleted(), classifyEmpty(), classifySession() (+19 more)

### Community 5 - "cli.js"
Cohesion: 0.14
Nodes (25): run(), { version }, buildSettingsBlock(), confirm(), __dirname, formatHookLine(), HOOKS_INSTALL_DIR, hooksCommand() (+17 more)

### Community 6 - "package.json"
Cohesion: 0.07
Nodes (31): bin, cto, bugs, url, dependencies, @anthropic-ai/tokenizer@0.0.4, chalk@^6.0.0, commander@^15.0.0 (+23 more)

### Community 7 - "Task Completion: [Task Name]"
Cohesion: 0.06
Nodes (29): Bugs Fixed, Changes Made, Commits, Decisions Made, Features Implemented, Files Created, Files Deleted/Archived, Files Modified (+21 more)

### Community 8 - "audit.js"
Cohesion: 0.12
Nodes (24): [2.3.11] — 2026-05-20, Changed, applyFixes(), auditCommand(), buildFixSummary(), check(), checkClaudeMdContent(), checkIgnoreContent() (+16 more)

### Community 9 - "Setup Claude Code Documentation for [Nuxt.js Project Name]"
Cohesion: 0.07
Nodes (29): 2. Not Using useFetch/useAsyncData for Data Fetching, 3. Accessing window/document Without Client-Side Check, 4. Not Defining Server Route Return Types, 5. Not Using Middleware Correctly, App State (app.vue), ARCHITECTURE_MAP.md, Catch-all Routes, COMMON_MISTAKES.md (+21 more)

### Community 10 - "Setup Claude Code Documentation for [NestJS Project Name]"
Cohesion: 0.07
Nodes (28): 2. Not Using DTOs with Validation, 3. Business Logic in Controllers, 4. Not Handling Exceptions Properly, 5. Not Using ConfigModule for Environment Variables, ARCHITECTURE_MAP.md, COMMON_MISTAKES.md, Controller Tests, Custom Providers (+20 more)

### Community 11 - "with"
Cohesion: 0.08
Nodes (25): jobs, trivy, name, on, pull_request, schedule, permissions, actions (+17 more)

### Community 12 - "Quick Start Guide"
Cohesion: 0.08
Nodes (25): 1. Copy the Setup Prompt, 1. Start Session, 2. Open Claude Code, 2. User Requests Feature, 3. Claude Loads Relevant Docs, 3. Paste and Provide Context, 4. Let Claude Work, 4. Task Completion (+17 more)

### Community 13 - "Setup Claude Code Documentation for [Angular Project Name]"
Cohesion: 0.08
Nodes (24): 2. Mutating Input Properties, 3. Not Using OnPush Change Detection, 4. Importing Entire NgModule Instead of Standalone Components, 5. Not Using trackBy in *ngFor, Angular-Specific Content, ARCHITECTURE_MAP.md, COMMON_MISTAKES.md, Environment Variables (+16 more)

### Community 14 - "Setup Claude Code Documentation for [Laravel Project Name]"
Cohesion: 0.08
Nodes (24): 2. Not Using Form Requests for Validation, 3. Mass Assignment Vulnerabilities, 4. Not Using Transactions for Multiple DB Operations, 5. Exposing Sensitive Data in API Responses, API Controller, API Resource, API Tests, ARCHITECTURE_MAP.md (+16 more)

### Community 15 - "Setup Claude Code Documentation for [Rails Project Name]"
Cohesion: 0.08
Nodes (24): 2. Not Using Strong Parameters, 3. Fat Controllers, Skinny Models (Should Be Opposite!), 4. Not Handling Failed Validations Properly, 5. Exposing Secrets in Git, API Controller (JSON), ARCHITECTURE_MAP.md, Association Setup, Background Job (+16 more)

### Community 16 - "Setup Claude Code Documentation for [Django Project Name]"
Cohesion: 0.09
Nodes (23): 2. Not Using get_object_or_404, 3. Hardcoding SECRET_KEY and Credentials, 4. Not Using Migrations Properly, 5. Not Using Django Forms for Validation, API Tests (DRF), ARCHITECTURE_MAP.md, Authentication, Basic Model (+15 more)

### Community 17 - "test"
Cohesion: 0.10
Nodes (20): jobs, test, node-version, name, on, pull_request, push, branches (+12 more)

### Community 18 - "Available Examples"
Cohesion: 0.11
Nodes (18): [Angular](angular.md), Available Examples, Contributing New Examples, [Django](django.md), [Express.js](express.md), [FastAPI / Flask](fastapi.md), Framework Examples, [Go (Gin/chi)](go.md) (+10 more)

### Community 19 - "Tasks to Complete"
Cohesion: 0.11
Nodes (18): 10. Validation, 1. Analyze Project Structure, 2. Create Core Documentation Structure, 3. Create .claude/ Directory Structure, 4. Create docs/ Directory Structure, 5. Create .claudeignore, 6. Content to Create, 7. Project-Specific Topics (+10 more)

### Community 20 - "watch.js"
Cohesion: 0.23
Nodes (14): bar(), buildFileRows(), buildWatchDisplay(), formatFileRow(), formatWriteLogRow(), parseWriteLogEntries(), setupDirWatchers(), setupFileWatchers() (+6 more)

### Community 21 - "TASK-04: `.ctorc` shared config file for hook thresholds (issue #23)"
Cohesion: 0.12
Nodes (11): Backlog, Index, TASK-03 [reporting] — label token counts as estimates, Gotchas, Implementation, Proof, Scope decision, Source (+3 more)

### Community 22 - "Changelog"
Cohesion: 0.14
Nodes (14): [2.3.0] — 2026-05-20, [2.3.15] — 2026-05-20, [2.3.16] — 2026-05-20, [2.3.2] — 2026-05-20, [2.3.5] — 2026-05-20, Added, Added, Changed (+6 more)

### Community 23 - "Next.js-Specific Content"
Cohesion: 0.14
Nodes (13): 3. Improper Image Optimization, 4. Not Using Next.js Link, 5. Forgetting Environment Variables Prefix, ARCHITECTURE_MAP.md, COMMON_MISTAKES.md, Expected Structure After Setup, Next.js Setup Example, Next.js-Specific Content (+5 more)

### Community 24 - "examples/README.md"
Cohesion: 0.15
Nodes (6): Angular Setup Example, Django Setup Example, Laravel Setup Example, NestJS Setup Example, Nuxt.js Setup Example, Ruby on Rails Setup Example

### Community 25 - "Setup Claude Code Documentation for [Express Project Name]"
Cohesion: 0.17
Nodes (11): ARCHITECTURE_MAP.md, COMMON_MISTAKES.md, docs/learnings/, Expected Structure After Setup, Express.js Setup Example, Express-Specific Content, Project Context, QUICK_REFERENCE.md (+3 more)

### Community 26 - "Setup Claude Code Documentation for [Vue.js Project Name]"
Cohesion: 0.20
Nodes (9): Navigation Guards, Options API (Legacy), Programmatic Navigation, Project Context, Setup Claude Code Documentation for [Vue.js Project Name], Use Universal Setup, Using in Components, Vue.js Setup Example (+1 more)

### Community 27 - "FastAPI-Specific Content"
Cohesion: 0.22
Nodes (8): ARCHITECTURE_MAP.md, .claudeignore additions, FastAPI / Flask Setup Example, FastAPI-Specific Content, Project Context, Pydantic v2 model, Setup Claude Code Documentation for [FastAPI Project Name], Use Universal Setup

### Community 28 - "Go-Specific Content"
Cohesion: 0.22
Nodes (8): ARCHITECTURE_MAP.md, .claudeignore additions, Go (Gin / chi) Setup Example, Go-Specific Content, Interface-based service, Project Context, Setup Claude Code Documentation for [Go Project Name], Use Universal Setup

### Community 29 - "Setup Claude Code Documentation for [Spring Boot Project Name]"
Cohesion: 0.22
Nodes (8): ARCHITECTURE_MAP.md, .claudeignore additions, JPA Repository, Project Context, Setup Claude Code Documentation for [Spring Boot Project Name], Spring Boot Setup Example, Spring Boot-Specific Content, Use Universal Setup

### Community 30 - "Setup Claude Code Documentation for [Svelte Project Name]"
Cohesion: 0.22
Nodes (8): ARCHITECTURE_MAP.md, .claudeignore additions, Load function, Project Context, Setup Claude Code Documentation for [Svelte Project Name], Svelte-Specific Content, Svelte / SvelteKit Setup Example, Use Universal Setup

### Community 31 - "Vue.js-Specific Content"
Cohesion: 0.22
Nodes (9): 2. Not Using Key in v-for, 3. Forgetting ref() for Reactive State, 4. Not Cleaning Up Side Effects, 5. Computed vs Methods Confusion, ARCHITECTURE_MAP.md, COMMON_MISTAKES.md, Composables (Reusable Logic), Props and Emits (+1 more)

### Community 32 - "updates"
Cohesion: 0.22
Nodes (8): day, interval, updates, directory, open-pull-requests-limit, package-ecosystem, schedule, version

### Community 33 - "Pull Request"
Cohesion: 0.25
Nodes (7): Additional Notes, Changes Made, Checklist, Description, Framework Example (if applicable), Pull Request, Type of Change

### Community 34 - "bug_report.md"
Cohesion: 0.29
Nodes (6): Actual Behavior, Additional Context, Bug Description, Environment, Expected Behavior, Steps to Reproduce

### Community 35 - "Contributor Covenant Code of Conduct"
Cohesion: 0.33
Nodes (5): Attribution, Contributor Covenant Code of Conduct, Enforcement, Our Pledge, Our Standards

### Community 36 - "feature_request.md"
Cohesion: 0.33
Nodes (5): Additional Context, Alternatives Considered, Feature Description, Proposed Solution, Use Case

### Community 37 - "framework_example.md"
Cohesion: 0.33
Nodes (5): Additional Notes, Framework Information, I plan to include:, Tested In, Token Savings Estimate

### Community 38 - "install.sh"
Cohesion: 0.53
Nodes (4): die(), info(), ok(), install.sh script

### Community 39 - "compare-installs.sh"
Cohesion: 0.53
Nodes (4): fail(), ok(), section(), compare-installs.sh script

### Community 40 - "load-ctorc.sh"
Cohesion: 0.33
Nodes (3): load-ctorc.sh script, pre-tool-token-guard.sh script, user-prompt-inject-context.sh script

### Community 41 - "[1.0.0] - 2025-11-11"
Cohesion: 0.40
Nodes (5): [1.0.0] - 2025-11-11, Added, Documentation, Features, Success Metrics

### Community 42 - "[2.2.0] — 2026-05-20"
Cohesion: 0.40
Nodes (5): [2.2.0] — 2026-05-20, Added — Framework intelligence, Added — Maintenance commands, Added — Two new hooks (all 5 event types now covered), Tests

### Community 43 - "[1.1.0] - 2025-11-11"
Cohesion: 0.50
Nodes (4): [1.1.0] - 2025-11-11, Added, Changed, Features

### Community 44 - "[1.2.0] - 2025-11-11"
Cohesion: 0.50
Nodes (4): [1.2.0] - 2025-11-11, Added, Changed, Metrics

### Community 45 - "[1.3.0] - 2025-11-11"
Cohesion: 0.50
Nodes (4): [1.3.0] - 2025-11-11, Added, Changed, Metrics

### Community 46 - "[1.4.0] - 2025-11-11"
Cohesion: 0.50
Nodes (4): [1.4.0] - 2025-11-11, Added, Changed, Metrics

### Community 47 - "[1.5.0] - 2025-11-11"
Cohesion: 0.50
Nodes (4): [1.5.0] - 2025-11-11, Added, Changed, Metrics

### Community 48 - "[2.1.0] — 2026-05-20"
Cohesion: 0.50
Nodes (4): [2.1.0] — 2026-05-20, Added — Hook management CLI, Added — Hooks ecosystem, Added — npm CLI (`cto` binary)

### Community 49 - "[2.3.3] — 2026-05-20"
Cohesion: 0.50
Nodes (4): [2.3.3] — 2026-05-20, Added, Changed, Tests

### Community 50 - "[2.3.6] — 2026-05-20"
Cohesion: 0.50
Nodes (4): [2.3.6] — 2026-05-20, Changed, Fixed, Tests

### Community 51 - "[2.3.8] — 2026-05-20"
Cohesion: 0.50
Nodes (4): [2.3.8] — 2026-05-20, Added, Changed, Tests

### Community 52 - "[2.3.9] — 2026-05-20"
Cohesion: 0.50
Nodes (4): [2.3.9] — 2026-05-20, Added, Changed, Tests

### Community 53 - "Testing with Pinia"
Cohesion: 0.50
Nodes (4): Environment Variables, Pinia Store, Testing with Pinia, Vue Router Navigation

### Community 55 - "[2.3.10] — 2026-05-20"
Cohesion: 0.67
Nodes (3): [2.3.10] — 2026-05-20, Added, Tests

### Community 56 - "[2.3.12] — 2026-05-20"
Cohesion: 0.67
Nodes (3): [2.3.12] — 2026-05-20, Added, Fixed

### Community 57 - "[2.3.13] — 2026-05-20"
Cohesion: 0.67
Nodes (3): [2.3.13] — 2026-05-20, Added, Changed

### Community 58 - "[2.3.14] — 2026-05-20"
Cohesion: 0.67
Nodes (3): [2.3.14] — 2026-05-20, Added, Fixed

### Community 59 - "[2.3.1] — 2026-05-20"
Cohesion: 0.67
Nodes (3): [2.3.1] — 2026-05-20, Changed, Fixed

### Community 60 - "[2.3.4] — 2026-05-20"
Cohesion: 0.67
Nodes (3): [2.3.4] — 2026-05-20, Added, Changed

### Community 61 - "[2.3.7] — 2026-05-20"
Cohesion: 0.67
Nodes (3): [2.3.7] — 2026-05-20, Changed, Tests

## Knowledge Gaps
- **12 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Changelog` connect `Changelog` to `Claude Token Optimizer`, `audit.js`, `[1.0.0] - 2025-11-11`, `[2.2.0] — 2026-05-20`, `[1.1.0] - 2025-11-11`, `[1.2.0] - 2025-11-11`, `[1.3.0] - 2025-11-11`, `[1.4.0] - 2025-11-11`, `[1.5.0] - 2025-11-11`, `[2.1.0] — 2026-05-20`, `[2.3.3] — 2026-05-20`, `[2.3.6] — 2026-05-20`, `[2.3.8] — 2026-05-20`, `[2.3.9] — 2026-05-20`, `[2.3.10] — 2026-05-20`, `[2.3.12] — 2026-05-20`, `[2.3.13] — 2026-05-20`, `[2.3.14] — 2026-05-20`, `[2.3.1] — 2026-05-20`, `[2.3.4] — 2026-05-20`, `[2.3.7] — 2026-05-20`?**
  _High betweenness centrality (0.077) - this node is a cross-community bridge._
- **Should `ref_node_fs` be split into smaller, more focused modules?**
  _Cohesion score 0.0777928539122569 - nodes in this community are weakly interconnected._
- **Why does `measureCommand()` connect `ref_node_fs` to `[2.3.6] — 2026-05-20`, `cli.js`?**
  _High betweenness centrality (0.044) - this node is a cross-community bridge._
- **Should `Documentation Maintenance Guide` be split into smaller, more focused modules?**
  _Cohesion score 0.044444444444444446 - nodes in this community are weakly interconnected._
- **Why does `[2.3.6] — 2026-05-20` connect `[2.3.6] — 2026-05-20` to `Changelog`?**
  _High betweenness centrality (0.042) - this node is a cross-community bridge._
- **Should `Claude Token Optimizer` be split into smaller, more focused modules?**
  _Cohesion score 0.046511627906976744 - nodes in this community are weakly interconnected._
- **Should `init.js` be split into smaller, more focused modules?**
  _Cohesion score 0.12195121951219512 - nodes in this community are weakly interconnected._