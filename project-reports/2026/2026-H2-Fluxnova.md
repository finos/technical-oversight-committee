# Fluxnova - Semi-Annual Report 2026 H2

*Submitted by Harish Malavade (Fidelity Investments) in [technical-oversight-committee#375](https://github.com/finos/technical-oversight-committee/issues/375), and raised as a pull request on his behalf by FINOS staff.*

**Project Maintainers:** Harish Malavade (Fidelity Investments), Prajwol Bhandari (Fidelity Investments), Pieter Schutte (NatWest), Gabor Herr (Deutsche Bank), Gabor Liptak (Capital One)

**Repository:**

- Core Engine: [finos/fluxnova-bpm-platform](https://github.com/finos/fluxnova-bpm-platform)
- Control Center UI: [finos/fluxnova-control-center](https://github.com/finos/fluxnova-control-center)
- Developer Toolbox: [finos/fluxnova-modeler](https://github.com/finos/fluxnova-modeler)

# Project Overview

Fluxnova is an open-source, enterprise-grade business process orchestration platform designed to automate, manage and optimize complex business workflows across applications, systems, humans, AI and services.

# Current Status

Fluxnova was launched in 2025 and has matured since then, with 4 major releases and 3 minor releases, including a hotfix that was delivered in a record time of 2 days.

**Key accomplishments**

- Core orchestration capabilities launched in November 2025, with major refactoring of the Camunda 7 Community Edition fork.
- Ranked #3 in terms of commits and growth out of ~67,000 open source projects, as announced at OSFF 2026.
- Adopted by 8 major organizations in the financial industry, as announced at OSFF, including Fidelity Investments, NatWest, Deutsche Bank, Capital One, TD Bank and Wells Fargo.
- A dedicated Fluxnova Con with 600+ participants.
- Playing a critical role in the FINOS AI governance posture by addressing deterministic AI automation.
- Established training and consulting partners to accelerate adoption across the industry.

**Major milestones achieved**

- 4 major and 3 minor releases since inception, including a hotfix delivered in a record 2 days and consumed by Fidelity Investments.
- Fluxnova 2.0 release, addressing critical end-of-life technologies such as Spring and vulnerabilities such as password exposure inherited from the initial fork, to make it enterprise ready for scaling adoption.
- Fidelity Investments adoption of the platform, with over 100 business processes, as noted at OSFF London 2026.
- Deutsche Bank adoption, as noted at OSFF London 2026.
- Release of Control Center, a brand new process monitoring and process management UI.
- AI features to enable AI orchestration: Agentic Ad-hoc Subprocess, MCP Start Event and LLM tasks.

**New features or capabilities delivered**

- New Control Center UI providing visibility and insights into process executions within the Fluxnova platform.
- Production support capabilities such as token movement, process migration and incident management.
- Dashboards with key process metrics such as running transactions, incidents and heat maps.
- New rule engine screen to manage DMN (decision models), with the ability to execute and view rules with their inputs and outputs.
- Backward compatibility plugin for the Camunda 7 Community Edition project, for ease of migration.
- Ad-hoc subprocess for ad-hoc task execution.
- Agentic ad-hoc subprocess with LLM integrations, to drive non-deterministic behavior within a deterministic bounded context.
- MCP Start Event to expose a BPM process as a tool to an LLM.
- Bulk task and process operations, along with new APIs to enable integrations with organization-specific UIs.
- Restricted variables feature to protect PII (personally identifiable information) from being exposed in processes.

# Community & Contribution Metrics

- 96 contributors in total, across maintainers, consulting partners and FINOS.
- 1,912 total commits and 788 pull requests.
- 10 active companies contributing, across maintainers and consulting partners.
- Active contributions up by 50% as of last quarter.
- 211 issues closed in the last quarter.

**Contributors (new/active)**

- 9 maintainers and 27 active contributors.
- 10+ new contributors in the last quarter.

**Open PRs**

- Core Engine: [finos/fluxnova-bpm-platform/pulls](https://github.com/finos/fluxnova-bpm-platform/pulls)
- Control Center UI: [finos/fluxnova-control-center/pulls](https://github.com/finos/fluxnova-control-center/pulls)
- Developer Toolbox: [finos/fluxnova-modeler/pulls](https://github.com/finos/fluxnova-modeler/pulls)

**Open Issues**

- Core Engine: [finos/fluxnova-bpm-platform/discussions](https://github.com/finos/fluxnova-bpm-platform/discussions)
- Control Center UI: [finos/fluxnova-control-center/issues](https://github.com/finos/fluxnova-control-center/issues)
- Developer Toolbox: [finos/fluxnova-modeler/issues](https://github.com/finos/fluxnova-modeler/issues)

**Downloads/adoption indicators**

Public case studies:

- Deutsche Bank: [FINOS case study](https://www.finos.org/case-study-deutsche-bank-fluxnova-standardized)
- Fidelity Investments: [FINOS press release](https://www.finos.org/press/fidelity-investments-upgrades-finos-membership-to-platinum-reinforcing-its-strategic-commitment-to-open-source-collaboration-in-financial-services)

# Challenges & Blockers

- Keeping up with ongoing vulnerabilities and technology lifecycle management (TLM) in a timely manner.
- AI posture differs at every organization, so Fluxnova needs to build capabilities that meet the needs of all.

**Technical challenges**

- None.

**Resource constraints**

- FINOS-hosted LLM infrastructure for all AI integration testing.

# Roadmap & Goals for Next 6 Months

- Roadmap discussion: [finos/fluxnova-bpm-platform#358](https://github.com/finos/fluxnova-bpm-platform/discussions/358)
- Project board: [FINOS project 128](https://github.com/orgs/finos/projects/128)

**Goal**

Continue the momentum on scaling and adopting Fluxnova, along with enabling new features and functionality and more AI integrations.

**Upcoming milestones**

- Fluxnova 3.2 release in Q1 2027.

**Planned features/releases**

*Core Engine*

- Task pause/resume: the ability to track the effort a user spends working on a task more effectively. Works similarly to process suspend and resume, with APIs exposed to perform the operations and audit tracked at the user operation level.
- Custom task status: the ability to track business milestones while an operational user is working on a user task.
- Process configuration: the ability to add, remove and update runtime configurations in the Fluxnova database.
- Bug fixes, including restricted variables history.
- Spring Boot upgrade.
- CodeQL and vulnerability fixes.

*Modeler*

- Restricted and transient variables enhancements.
- Node.js upgrade.
- Bug fixes.

*Control Center*

- Variable search case sensitivity.
- Heat map at the process instance level.
- Process configuration admin screen.
- Prompt-based metrics.
- Plugins.
- Fluxnova MCP process/task metrics server.
- Enhancements to AI plugins.

# TOC Support Needed

**Lifecycle transition considerations**

- Fluxnova is requesting that the TOC accept the project into the [Graduated](https://community.finos.org/docs/governance/lifecycle-stages/graduated/) lifecycle stage.

**Resources**

- FINOS-hosted LLM infrastructure for AI integration testing (see Resource constraints above).

# Additional Information

- Graduation request and supporting links: [finos/community#462](https://github.com/finos/community/issues/462)
