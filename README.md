### Hi, I'm Leon 👋

Software QA & AI Agent Reliability Engineer with a background in **Information Security** and system-reliability testing across **autonomous driving (Pony.ai), automotive infotainment (Tesla), fintech, and AI applications**.

Currently building **[SurfaceLoom](https://github.com/LeonEvo1103/surfaceloom)** (execution-consistency E2E verification for AI agents across UI, protocol/MCP, tool ledgers, and external side effects) and **[Siever](https://github.com/LeonEvo1103/siever)** (isolated fault-injection test verification & CI test-quality auditing).

📫 **Contact**: [leony301199@gmail.com](mailto:leony301199@gmail.com) · Happy to connect on AI agent reliability, testing infrastructure, and open-source collaboration.

---

#### Featured Projects
- **[SurfaceLoom](https://github.com/LeonEvo1103/surfaceloom)** · [Docs](https://leonevo1103.github.io/surfaceloom/) · [Blog](https://leonevo1103.github.io/surfaceloom/blog/) · [npm (`@surfaceloom/*`)](https://www.npmjs.com/package/@surfaceloom/test) · [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=surfaceloom)
  - Deterministic browser (Playwright), native desktop (macOS AX / Windows UIA), and headless protocol (`@surfaceloom/test/protocol` HTTP/SSE/MCP) verification with cleanup truth and evidence-bound LLM Judge.
  - Listed in [Awesome Harness Engineering](https://github.com/ai-boost/awesome-harness-engineering#verification--ci-integration), [Awesome Agent Harness](https://github.com/Gloriaameng/Awesome-Agent-Harness), [Awesome AI Testing](https://github.com/tugkanboz/awesome-ai-testing#llm-and-ai-system-testing), [Awesome Testing](https://github.com/TheJambo/awesome-testing#ai--llm-testing), [Awesome Claude](https://github.com/JSONbored/awesome-claude/blob/main/content/skills/surfaceloom.mdx), and [Agentic Awesome Skills](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/surfaceloom-verify/SKILL.md).
- **[Siever](https://github.com/LeonEvo1103/siever)** · [Empirical Study](https://leonevo1103.github.io/surfaceloom/blog/siever-mutation-testing-empirical-study.html)
  - Audits what CI actually protects, flags fake-green assertions and permanently skipped suites, and verifies critical test gaps via isolated worktree fault injection (`--prove`).

---

#### Open-Source Contributions

Focused on async cancellation, state & side-effect consistency, and runtime reliability across open-source AI agent platforms and developer tools.

##### Merged Upstream Fixes

| Repository | Stars | Landed Fixes | Highlights |
|---|---:|---:|---|
| **[stablyai/orca](https://github.com/stablyai/orca)** | 197k+ | **31** *(Top-30 Contributor)* | 29 direct merges + 2 co-authored fixes across cross-layer layout & power resume ([#74976](https://github.com/stablyai/orca/pull/74976), [#76376](https://github.com/stablyai/orca/pull/76376)), automations ([#73588](https://github.com/stablyai/orca/pull/73588), [#73593](https://github.com/stablyai/orca/pull/73593), [#74015](https://github.com/stablyai/orca/pull/74015)), MCP & OMP ([#74087](https://github.com/stablyai/orca/pull/74087), [#74089](https://github.com/stablyai/orca/pull/74089), [#74091](https://github.com/stablyai/orca/pull/74091), [#75826](https://github.com/stablyai/orca/pull/75826)), ACP & Native Chat ([#73595](https://github.com/stablyai/orca/pull/73595), [#74774](https://github.com/stablyai/orca/pull/74774)), GitHub / SSH / Ports / Lark / Telegram ([#76370](https://github.com/stablyai/orca/pull/76370), [#76372](https://github.com/stablyai/orca/pull/76372), [#76366](https://github.com/stablyai/orca/pull/76366), [#76363](https://github.com/stablyai/orca/pull/76363), [#76361](https://github.com/stablyai/orca/pull/76361), [#76414](https://github.com/stablyai/orca/pull/76414)), Source Control & Markdown preview ([#76410](https://github.com/stablyai/orca/pull/76410), [#76408](https://github.com/stablyai/orca/pull/76408)), Codex & Drive ([#75832](https://github.com/stablyai/orca/pull/75832), [#75828](https://github.com/stablyai/orca/pull/75828)), WSL & Windows persistence ([#74876](https://github.com/stablyai/orca/pull/74876), [#75887](https://github.com/stablyai/orca/pull/75887)), workspaces, ephemeral VM, Git, editors & CLI ([#75834](https://github.com/stablyai/orca/pull/75834), [#74049](https://github.com/stablyai/orca/pull/74049), [#74150](https://github.com/stablyai/orca/pull/74150), [#74461](https://github.com/stablyai/orca/pull/74461), [#74465](https://github.com/stablyai/orca/pull/74465), [#74468](https://github.com/stablyai/orca/pull/74468), [#74769](https://github.com/stablyai/orca/pull/74769), [#74776](https://github.com/stablyai/orca/pull/74776)) |
| **[lobehub/lobehub](https://github.com/lobehub/lobehub)** | 86k+ | **1** | Prevent duplicate tool approvals and honor Stop before persistence ([#25391](https://github.com/lobehub/lobehub/pull/25391)) |
| **[Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)** | 69k+ | **2** | Stop launching subsequent HTTP agent-flow steps after abort ([#7649](https://github.com/Mintplex-Labs/anything-llm/pull/7649)); emit non-streaming agent replies before usage metrics ([#7650](https://github.com/Mintplex-Labs/anything-llm/pull/7650)) |
| **[CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio)** | 54k+ | **1** | Ignore stale async image reads after closing or replacing upload ([#27485](https://github.com/CherryHQ/cherry-studio/pull/27485)) |
| **[mastra-ai/mastra](https://github.com/mastra-ai/mastra)** | 30k+ | **7** *(Contributor · 3 Cherry-Picked + 4 Upstream)* | 3 commits cherry-picked with authorship ([#34175](https://github.com/mastra-ai/mastra/pull/34175), [#34177](https://github.com/mastra-ai/mastra/pull/34177), [#34182](https://github.com/mastra-ai/mastra/pull/34182)) + 4 prior upstream fixes ([#33216](https://github.com/mastra-ai/mastra/pull/33216), [#33354](https://github.com/mastra-ai/mastra/pull/33354), [#34011](https://github.com/mastra-ai/mastra/pull/34011), [#34022](https://github.com/mastra-ai/mastra/pull/34022)), with [#34176](https://github.com/mastra-ai/mastra/pull/34176) & [#34178](https://github.com/mastra-ai/mastra/pull/34178) queued |

- **Active PRs in Review**: [Supabase MCP](https://github.com/supabase/mcp/pull/759) ([#759](https://github.com/supabase/mcp/pull/759), [#761](https://github.com/supabase/mcp/pull/761), [#763](https://github.com/supabase/mcp/pull/763)), [Supabase Evals](https://github.com/supabase/evals/pull/624) ([#622](https://github.com/supabase/evals/pull/622), [#623](https://github.com/supabase/evals/pull/623), [#624](https://github.com/supabase/evals/pull/624)), [n8n](https://github.com/n8n-io/n8n/pull/48254) (`214k+ ★`, [#48254](https://github.com/n8n-io/n8n/pull/48254), [#48255](https://github.com/n8n-io/n8n/pull/48255)), [LobeHub](https://github.com/lobehub/lobehub/pull/25485) ([#25389](https://github.com/lobehub/lobehub/pull/25389), [#25485](https://github.com/lobehub/lobehub/pull/25485), [#25486](https://github.com/lobehub/lobehub/pull/25486)), [OpenCode](https://github.com/anomalyco/opencode/pull/70790), [Dify](https://github.com/langgenius/dify/pull/48434), [OpenHands](https://github.com/OpenHands/OpenHands/pull/20672), [Cline](https://github.com/cline/cline/pull/16088), [LibreChat](https://github.com/LibreChat-AI/LibreChat/pull/20154), [Continue](https://github.com/continuedev/continue/pull/13560), [Vercel AI SDK](https://github.com/vercel/ai/pull/26172), [Langflow](https://github.com/langflow-ai/langflow/pull/16997), and [Jan](https://github.com/janhq/jan/pull/9838).

---

#### Core Stack
`TypeScript` · `Python` · `Playwright` · `Vitest` · `Pytest` · `MCP` · `Linux` · `macOS AX / Windows UIA`
