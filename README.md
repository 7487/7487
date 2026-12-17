<p align="right"><a href="https://github.com/7487/7487/blob/main/README.zh-CN.md">简体中文</a></p>

# ZhiQi

**AI Agent & LLM Engineering**

Building reliable AI applications and the systems behind them.

My work spans AI coding tools, LLM applications, and backend engineering. My background includes cloud / IaaS and GPU-related development at **Baidu**, and AI coding tools at **Alibaba Taotian**.

**Focus:** Agent workflows · AI Code Review · SDK reliability · CI/CD · Retrieval & memory

## Selected upstream contributions

A selection of **merged pull requests**, focused on correctness, compatibility, and regression prevention.

| Project | My contribution | Merged PRs |
| :--- | :--- | :--- |
| **AMD GAIA** | Fixed a release-test gate that silently swallowed failures; corrected backend-test dependencies and added workflow contract tests. | [#3573](https://github.com/amd/gaia/pull/3573) |
| **PR-Agent** | Fixed inline-comment line resolution in the Bitbucket Cloud and Server providers, preserving the existing integer-line path. | [#3136](https://github.com/The-PR-Agent/pr-agent/pull/3136) |
| **OpenSandbox** | Bounded readiness-polling sleeps by the remaining timeout budget in the Go, JavaScript, and Kotlin SDKs; added regression coverage. | [Go #1744](https://github.com/opensandbox-group/OpenSandbox/pull/1744) · [JS #1745](https://github.com/opensandbox-group/OpenSandbox/pull/1745) · [Kotlin #1747](https://github.com/opensandbox-group/OpenSandbox/pull/1747) |
| **OPA Gatekeeper** | Fixed startup failures when running only the status operation by separating validation and status controller setup. | [#4780](https://github.com/open-policy-agent/gatekeeper/pull/4780) |
| **Loom** | Made `code.impact` and `code.test_gate` report stale compiler-index seed files when analysis could rely on an outdated graph. | [#3242](https://github.com/ClickHouse/loom/pull/3242) |
| **Reticle** | Added a byte limit to the offline event queue and preserved Git-tracked saved flows during deduplication. | [Queue #2417](https://github.com/reticlehq/reticle/pull/2417) · [Flows #2386](https://github.com/reticlehq/reticle/pull/2386) |
| **ToolHive** | Fixed `thv run` so the custom CA, JWKS token file, and HTTP opt-in flags reach the OIDC validator. | [#6529](https://github.com/stacklok/toolhive/pull/6529) |
| **ArcadeDB** | Fixed cluster failover to try other replicas when a topology refresh fails, keeping the last valid routing state. | [#11349](https://github.com/ArcadeData/arcadedb/pull/11349) |
| **Local Deep Research** | Fixed News “Run Once” to use the selected provider and model while preserving colons in Ollama IDs. Classified redirected PDF download 403s so open-access downloads remain retryable. | [News #6694](https://github.com/LearningCircuit/local-deep-research/pull/6694) · [PDF #8533](https://github.com/LearningCircuit/local-deep-research/pull/8533) |
| **Semantica** | Removed redundant vector deletion during memory erasure; removed signed Neptune authentication material from logs and added regression tests. | [Memory #1379](https://github.com/semantica-agi/semantica/pull/1379) · [Security #1373](https://github.com/semantica-agi/semantica/pull/1373) |
| **Apache Superset** | Fixed out-of-range pagination after table filtering; isolated cell-formatting errors so invalid values fall back without disrupting other cells. | [Pagination #39661](https://github.com/apache/superset/pull/39661) · [Formatting #39658](https://github.com/apache/superset/pull/39658) |

[Explore more merged contributions →](https://github.com/search?q=is%3Apr+is%3Amerged+author%3A7487+-user%3A7487&type=pullrequests)

## Personal tooling

### [Harness Loop Coding](https://github.com/7487/Harness_Loop_Coding)

Workspace templates for **Claude Code** and **Codex CLI**, with separate layouts for agent instructions, MCP setup, and shell-driven coding loops.

The repository keeps the two toolchains separate: `cc/` for Claude Code and `codex/` for Codex CLI.

### [EwokOS VM Images](https://github.com/7487/ewokos-vm-images)

Community VM image releases based on [MisaZhu/ewokos](https://github.com/MisaZhu/ewokos), with ARM64 desktop, ARM64 console, and x86-64 PC packages, QEMU launchers, and checksums. [Release v2026.12.05](https://github.com/7487/ewokos-vm-images/releases/tag/v2026.12.05)

## How I approach engineering

**Reproduce the failure → understand the contract → make a focused change → add regression coverage.**

I care about explicit failure handling, predictable timeout behavior, backward compatibility, and tests that catch the original bug—not just exercise the happy path.

**Working stack:** Python · Go · Java · TypeScript / JavaScript · GitHub Actions

---

Open to technical discussions about agent tooling, AI-assisted development, and reliable LLM systems.

## Starred repositories

[Browse my categorized GitHub Stars (简体中文)](STAR_CATEGORIES.zh-CN.md) · [JSON index](star-categories.json)
