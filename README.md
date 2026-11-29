# HelixHarness

[![CI](https://github.com/redoufu/helixharness/actions/workflows/cross-platform.yml/badge.svg)](https://github.com/redoufu/helixharness/actions/workflows/cross-platform.yml)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

**English** | [简体中文](README.zh-CN.md)

> **Built to Adapt. Designed to Evolve.**
>
> Your team's engineering DNA, carried into AI development.

**HelixHarness helps your team build its own AI coding harness on Codex, Claude Code, Cursor, [OpenCode (macOS Stable)](docs/opencode-testing.md) and [Qoder](helixharness/hosts/qoder/installer.md).** It brings your business knowledge, engineering rules and development workflow into the agent's work—from requirements through implementation, tests, review and archive. Verified lessons stay with the project, ready for the next feature.

Start with the plugin. When you want to improve the harness itself, the optional **helixharness-platform** lets maintainers observe usage, compare framework versions and evaluate candidate improvements before adopting them.

**9 commands · Codex / Claude Code / Cursor / [OpenCode (macOS Stable)](docs/opencode-testing.md) / [Qoder](helixharness/hosts/qoder/installer.md) · Single repo / multi-repo Workspace · Apache-2.0**

[Quick start](#quick-start) · [See it in action](#see-it-in-action) · [The name](#the-story-behind-the-name) · [Why HelixHarness](#why-helixharness) · [Framework iteration platform](#a-platform-for-iterating-on-helixharness) · [User guide](docs/user-guide.md)

## Quick start

Python 3.10+, Git, and a plugin-capable host that is already signed in or has a working model configuration. OS limits, Windows Cursor, Qoder on Windows, and the OpenCode Stable boundary are in [platform support](docs/platform-support.md).

The root marketplace installs the `helixharness/` plugin, not the platform. To change the plugin from a local checkout, use [developer installation](docs/installation.md#developer-installation). Hook checks, updates and uninstall are in the [installation guide](docs/installation.md).

### Install

**Codex**

```bash
codex plugin marketplace add https://github.com/didi/helixharness.git
codex plugin add helix@helixharness-marketplace
```

**Claude Code**

```bash
claude plugin marketplace add https://github.com/didi/helixharness.git
claude plugin install helix@helixharness-marketplace
```

**Cursor**

A team administrator imports the published repository into the team marketplace: **Dashboard → Plugins & MCPs → Add Marketplace → Import from Repo**, with `https://github.com/didi/helixharness.git`. You then open **Customize → helix → Install**, reload the window, and start a new Agent. Commands use `/helix-init`, `/helix-propose`, and the same hyphen form for the other seven. Helix already has marketplace manifests; a searchable public Cursor Marketplace listing requires a separate submission and review. Native acceptance covers macOS. See [marketplace setup, optional Local installation and capability limits](docs/installation.md#cursor-preview).

**OpenCode (macOS, 2.3.2)**

```bash
git clone https://github.com/didi/helixharness.git /absolute/path/to/helixharness-source
```

Add that checkout's `helixharness/` directory to the `plugins` array in project or global `opencode.json(c)`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["/absolute/path/to/helixharness-source/helixharness"]
}
```

Use the directory that contains the plugin `package.json`. On the verified 2.3.2 client, native `plugin add` accepts npm or Git package specs and does not install this repository layout. Restart or reload OpenCode and open a new session. Steps and limits: [local-directory installation](docs/installation.md#opencode-local-directory-installation-verified-with-232) · [OpenCode limits](docs/platform-support.md#opencode-limits).

**Qoder (preview, local ZIP)**

Qoder has no marketplace CLI. Clone the repository, build a ZIP from the plugin directory, and install that file:

```bash
git clone https://github.com/didi/helixharness.git
cd helixharness/helixharness
python3 scripts/package_qoder_plugin.py
```

In **Extensions → Install local plugin**, choose `dist/helix-<version>.zip`, or ask the assistant to call `qoder-settings.install_extension` with that absolute path. Open a new session afterwards. Upgrades install a new ZIP, and `/helix:update` stays unsupported. Packaging and capability boundaries are in the [Qoder installer](helixharness/hosts/qoder/installer.md).

### See it in action

This synthetic walkthrough uses the [task-filter example](examples/README.md). Copy `examples/starter` into its own Git repository, open a new agent session there, and type the commands in the conversation.

Codex, Claude Code, OpenCode and Qoder:

```text
You
/helix:init

HelixHarness
Writes docs/harness and docs/knowledge for this repository, and project hooks on hosts that support them. Asks whether to enable telemetry. Leave telemetry off for this example.

You
/helix:propose task-filter ./requirements/task-filter.md --loop

HelixHarness
Reads requirements/task-filter.md: add an optional status filter to list_tasks (all, open, done), keep the original order, return [] when nothing matches, raise ValueError for any other status, and leave the input unchanged. Confirms those six acceptance criteria, then runs Propose → Apply → Archive. It pauses for a decision or a blocker. It does not publish or deploy.

You
Confirm the proposed spec.

HelixHarness
Implements the filter, adds behavior tests, records verify-report.md, and archives the feature under docs/specs/completed/task-filter/.
```

Cursor uses the hyphen form with the same arguments:

```text
/helix-init
/helix-propose task-filter ./requirements/task-filter.md --loop
```

On Qoder the nine entries are thin skills under `hosts/qoder/skills/`, invoked as `helix:<command>`. The product name is **HelixHarness**; the plugin ID and command namespace are **`helix`**.

`--loop` runs Propose → Apply → Archive and pauses when a decision is required. You can also run `/helix:propose`, `/helix:apply` and `/helix:archive` separately. Inspect progress with `/helix:status` (Cursor: `/helix-status`) and telemetry consent with `/helix:config` (Cursor: `/helix-config`). The example's acceptance script fails on the starter and checks the filter after the workflow. [All nine commands](docs/user-guide.md#commands).

## The story behind the name

Every team has its own way of building software: the business rules it protects, the architecture it works within, the checks it trusts and the lessons it has learned. Together, these form its **engineering DNA**.

**Helix** evokes the DNA double helix: knowledge carried forward and refined over time. **Harness** gives that knowledge a role in execution—the context, constraints and workflow that guide a coding agent through real project work.

Born from engineering practice in Didi's financial technology team, HelixHarness brings these ideas together. Project knowledge and rules help it adapt to your team; verified lessons retained at Archive give later tasks a stronger starting point. For framework maintainers, observations and controlled evaluations inform the next change, with adoption kept in human hands.

**The code ships. The knowledge stays. The harness evolves.**

## Why HelixHarness

| Capability | What it means in your project |
| --- | --- |
| **A Harness grounded in your project** | Repository instructions and indexed project constraints give the agent concrete engineering rules to follow during planning and implementation. |
| **Knowledge that compounds** | Stable, verified business rules, interface boundaries and implementation lessons can be recorded at Archive after your confirmation, then reused in later tasks. |
| **Context loaded when needed** | Harness and knowledge indexes guide which documents to load for the current requirement, task or archive step. The agent revisits context as the work changes. |
| **An inspectable development lifecycle** | Propose defines scope and acceptance; Apply implements, tests and reviews; Archive checks completion and records the outcome. Specs, tasks and evidence remain in the repository. |
| **Continuity across sessions and repositories** | Persisted workflow state supports resuming unfinished work. A multi-repo Workspace records repository responsibilities and coordinates work across services. |

Here, **Harness** means the project constraints and execution rules that guide the agent: what to read, which boundaries to respect and what evidence is required to finish. See the [context loading protocol](helixharness/reference/loading-protocol.md).

![Development workflow: project constraints and knowledge guide Propose and Apply; Archive retains verified knowledge after confirmation](docs/assets/readme-workflow-en.png)

### Your engineering DNA, made actionable

**Turn team experience into context your agent can use.** HelixHarness organizes project knowledge, engineering constraints, requirements and checks alongside your code, so they can be reviewed, reused and updated as the project evolves.

| Part | The question it answers | Where it lives in your project |
| --- | --- | --- |
| **Knowledge · Project understanding** | How does this system work? Which business rules and past decisions matter? | `docs/knowledge/` |
| **Harness · Engineering constraints** | Which development rules and architectural boundaries must the agent respect? | `docs/harness/` |
| **Specs · Task contracts** | What are we building, and what evidence will demonstrate completion? | `docs/specs/` |
| **Hooks · Checks and gates** | Which checks apply at key execution and review stages? | `docs/hooks/` and host hook configuration |

Knowledge and Harness indexes guide context loading. Specs hold each task's scope, plan and verification evidence. Hooks combine host runtime hooks, workflow gates and review checklists; their execution depends on the host and workflow configuration. See the [context loading protocol](helixharness/reference/loading-protocol.md) and [hook setup](docs/installation.md).

### What knowledge reuse looks like

Suppose a refund feature establishes a state transition rule and a cross-service interface boundary. After implementation and verification, Archive proposes the stable knowledge to retain, and you confirm the update. When the next refund-related feature starts, Propose and Apply can load that knowledge through the index, giving the agent an existing project reference to work from.

Knowledge accumulates as **reviewable repository documents**. You control what becomes shared project knowledge.

**Start with the plugin alone.** It works independently of the platform. The [task-filter example](examples/README.md) includes a starter project, a requirement and an independent acceptance check.

## How it relates to Superpowers and OpenSpec

These projects offer useful, overlapping approaches to agent-assisted development. This comparison highlights their emphasis:

| Project | Emphasis |
| --- | --- |
| [Superpowers](https://github.com/obra/superpowers) | Composable development skills and practices: brainstorming, planning, TDD, subagent execution and code review. |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | Specification-driven change management: align on proposals, specs, design and tasks, then implement and archive changes. |
| **HelixHarness** | Bring project Harness constraints and reusable knowledge into the development lifecycle, with an optional platform to observe, evaluate and improve the framework itself. |

See [third-party notices](THIRD_PARTY_NOTICES.md) for attribution and related work.

## A platform for iterating on HelixHarness

**helixharness-platform serves maintainers who change HelixHarness's commands, workflow rules, skills and context-loading strategies.** It connects usage evidence, controlled version comparisons and candidate improvements into a framework iteration process.

| Capability | The question it helps answer | What you can inspect |
| --- | --- | --- |
| **Observability** | Where does HelixHarness encounter friction in actual use? | Workflow execution records, stage status, time and Token usage, rework and evidence quality. |
| **Evaluation** | Does this change improve the HelixHarness framework? | Frozen Base and Candidate versions exercised against the same Cases; inspect results, regression gates and execution evidence. |
| **Evolution** | Which framework change is worth testing next? | Evidence-backed hypotheses, isolated candidate changes and frozen experiments; review the proposal and decide whether to adopt the result. |

**The evaluation target is the HelixHarness framework version or change.** Development scenarios exercise that framework, and their outcomes provide evidence about its behavior. This platform supports framework iteration; it is not a general service for grading the business code HelixHarness generates.

![Framework iteration: observe, hypothesize, build a candidate, evaluate, review and adopt, then observe again](docs/assets/readme-evolution-en.png)

### Three views of framework iteration

<table>
  <tr>
    <th width="33%">Observability</th>
    <th width="33%">Evaluation</th>
    <th width="33%">Evolution</th>
  </tr>
  <tr>
    <td><a href="docs/assets/platform-observability.png"><img src="docs/assets/platform-observability.png" alt="Synthetic Demo: HelixHarness usage and stage observations" width="100%"></a></td>
    <td><a href="docs/assets/platform-evaluation.png"><img src="docs/assets/platform-evaluation.png" alt="Synthetic Demo: framework version evaluation and Mock results" width="100%"></a></td>
    <td><a href="docs/assets/platform-evolution.png"><img src="docs/assets/platform-evolution.png" alt="Synthetic Demo: framework evidence loop and evolution overview" width="100%"></a></td>
  </tr>
  <tr>
    <td>Locate workflow friction and resource usage.</td>
    <td>Inspect a controlled framework version comparison.</td>
    <td>Inspect the evidence loop and evolution overview.</td>
  </tr>
</table>

Click any screenshot to enlarge it. All three show the real platform UI with **synthetic demonstration data**. Evaluation uses Mock execution; the evolution view shows the evidence loop and synthetic evidence summary. These are interface examples, not measured improvements or real model results.

Real evaluation requires your own model service and calibrated Cases. Evolution proposals and candidate changes remain reviewable; adopting and publishing a framework change requires human decisions.

### Try the platform Demo

Download or clone the source first, then run these commands from the combined repository root:

macOS / Linux (Bash / Zsh):

```bash
cd helixharness-platform
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[server]"
python -m web_ui.demo --port 7860
```

Windows (PowerShell):

```powershell
cd helixharness-platform
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[server]"
python -m web_ui.demo --port 7860
```

For Windows CMD, use `.venv\Scripts\activate.bat` instead of the PowerShell activation command; the other Windows commands are the same.

Open [localhost:7860](http://127.0.0.1:7860). The Demo generates synthetic Case, Mock Run and telemetry data from bundled source examples in a temporary runtime directory. Generated databases, acceptance-test Runs and candidate workspaces are not included in the source or wheel. Background evolution and model analysis are disabled. The built-in Demo does not generate evolution hypotheses; the evolution screenshot shows the overview without generated hypotheses or candidates.

## Repository map

| Path | Purpose |
| --- | --- |
| [`helixharness/`](helixharness/README.md) | Agent plugin, workflow commands, host adapters and runtime tests |
| [`helixharness-platform/`](helixharness-platform/README.md) | Optional observability, evaluation and evolution for the HelixHarness framework |
| [`examples/`](examples/README.md) | Reproducible starter project and observable acceptance criteria |
| [`docs/`](docs/user-guide.md) | Configuration, workflows, troubleshooting and verification boundaries |

For version evaluation, point the platform at the source Git checkout or a directory inside it. It locates the plugin independently in each frozen commit, supporting standalone, combined and nested monorepo layouts. Multiple plugin copies require an explicit Git-relative path; no nested Git repository is required. [Evaluation setup](docs/user-guide.md#version-evaluation).

## Data and feedback

Telemetry is off until the user explicitly enables it. Async reporting and the optional feedback skill have **no default platform address**. Without a configured destination, feedback cannot be sent; the entrypoint remains available. Configuring an endpoint does not authorize sending feedback: the content and destination still require approval.

Report community bugs through [GitHub Issues](https://github.com/didi/helixharness/issues). A platform deployment is not required. Follow [SECURITY.md](SECURITY.md) for vulnerabilities. [Data and feedback details](docs/user-guide.md#feedback).

## Roadmap

Two planned directions will help more teams shape HelixHarness around their development practices:

- **More coding agents.** Extend support to more hosts beyond Codex, Claude Code, Cursor, [OpenCode (macOS Stable)](docs/opencode-testing.md) and [Qoder](helixharness/hosts/qoder/installer.md) so teams can use HelixHarness with more of their preferred tools.
- **Configurable workflows.** Let teams configure workflow stages and their order to fit their development process.

These are planned capabilities. The source supports Codex, Claude Code and Cursor, plus [OpenCode within its macOS Stable scope](docs/opencode-testing.md) and [Qoder through local ZIP installation](helixharness/hosts/qoder/installer.md), using the Propose → Apply → Archive workflow. Cursor native-client acceptance is tracked separately from automated contract tests. Share concrete use cases through the [contribution guide](CONTRIBUTING.md) to help shape these directions.

## Documentation and contribution

- [Installation and updates](docs/installation.md)
- [Complete user guide](docs/user-guide.md) · [中文指南](docs/user-guide.zh-CN.md)
- [Development and contribution](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md)

Source version: **HelixHarness 1.1.0 · helixharness-platform 1.0.0**.

## License

[Apache License 2.0](LICENSE). See [NOTICE](NOTICE) and [third-party notices](THIRD_PARTY_NOTICES.md) for attribution and separately licensed components.
