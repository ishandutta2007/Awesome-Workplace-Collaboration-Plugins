# Awesome-Workplace-Collaboration-Plugins

# Top Workplace Collaboration Plugins Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Team Chat, Video Conferencing, Project Management & Document Collaboration*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Workplace Collaboration Plugins**. These tools power team communication, real-time document editing, video meetings, and project tracking—the connective tissue of modern distributed work. The category spans from all-in-one suites (Slack, Teams, Google Workspace) to focused tools (Zoom, Notion, Linear) and their self-hosted, privacy-respecting equivalents.

**Examples** include Slack, Microsoft Teams, Google Workspace, Zoom, Notion, Asana, Jira, Linear, Rippling, Deel (and its Slack/Google Workspace plugins), and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting team chat, video conferencing, project management, and document collaboration—ideal for organizations prioritizing data sovereignty, homelab operators, and developers building vendor-neutral workplace stacks without per-seat SaaS lock-in.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Slack](https://slack.com/)**  
  Channel-based team messaging platform with extensive app directory, workflow builder, and huddles; the benchmark for workplace chat, with Deel offering an app access request plugin that lets workers request tools like Google Workspace or Slack directly from Slack .

- **[Microsoft Teams](https://www.microsoft.com/en-us/microsoft-teams/)**  
  Microsoft 365-integrated collaboration hub combining chat, video meetings, file storage, and app integration; widely deployed in enterprises, though its feature depth makes open-source replacement a multi-tool undertaking .

- **[Google Workspace](https://workspace.google.com/)**  
  Productivity suite (Docs, Sheets, Slides, Meet, Drive) with real-time collaboration and a marketplace of third-party add-ons; Deel supports Google Workspace as a requestable app via its Access Management integration .

- **[Zoom](https://zoom.us/)**  
  Video conferencing platform with webinars, rooms, and phone; dominant in enterprise meetings, with extensive marketplace integrations for scheduling and collaboration tools.

- **[Notion](https://www.notion.so/)**  
  All-in-one workspace combining documents, databases, wikis, and project boards; popular for its flexibility, though self-hosted alternatives are maturing rapidly .

- **[Asana](https://asana.com/)**  
  Project and task management platform with timeline views, portfolios, and automation; Deel integrates with Asana via Zapier to auto-create onboarding tasks when contracts are signed .

- **[Jira](https://www.atlassian.com/software/jira)**  
  Issue and project tracking for software teams, with agile boards, backlog management, and extensive marketplace plugins; the enterprise standard for engineering workflows.

- **[Linear](https://linear.app/)**  
  Streamlined issue tracking and project planning for software teams, known for speed and keyboard-first design; a modern alternative to Jira with a focused feature set.

- **[Rippling](https://www.rippling.com/)**  
  Unified HR, IT, and finance platform managing employee lifecycle, device provisioning, and app access; Deel's Access Management feature (powered by JumpCloud) competes in the same app-access governance space .

- **[Deel](https://www.deel.com/)**  
  Global HR and payroll platform with Slack and Google Workspace plugins for app access requests and workflow automation; its Slack integration allows workers to request access to tools directly from Slack, with approvals routed via Deel's hierarchy .

## Open-Source GitHub Projects

- **[Mattermost](https://github.com/mattermost/mattermost)**  
  Self-hosted Slack alternative with channels, file sharing, and extensive bot/webhook support; the open-source version has feature limitations compared to commercial tiers, but remains a mature enterprise option .

- **[Rocket.Chat](https://github.com/RocketChat/Rocket.Chat)**  
  Open-source team communication platform with channels, video calls, and marketplace apps; supports Matrix bridging and is widely used in regulated and sovereign deployments .

- **[Zulip](https://github.com/zulip/zulip)**  
  Threaded team chat with topic-based organization; notable for offering full functionality in its open-source edition with no commercial feature gating, unlike some competitors .

- **[Element (Matrix)](https://github.com/vector-im/element-web)**  
  Client for the Matrix decentralized messaging protocol; used by the European Commission for 40,000+ employees, with the goal of sovereign, end-to-end encrypted communication that complements rather than replaces Teams .

- **[Jitsi Meet](https://github.com/jitsi/jitsi-meet)**  
  Fully open-source video conferencing with screen sharing, recording, and dial-in; deployable on your own infrastructure with Docker, and widely used as a privacy-respecting Zoom alternative .

- **[BigBlueButton](https://github.com/bigbluebutton/bigbluebutton)**  
  Web conferencing system purpose-built for online learning, with breakout rooms, polling, and LMS integrations (Canvas, Moodle); strong for education use cases .

- **[Nextcloud Office (Collabora Online)](https://github.com/nextcloud/richdocuments)**  
  Self-hosted document collaboration suite pairing Nextcloud's file infrastructure with Collabora Online (LibreOffice-based); provides real-time editing of docs, sheets, and slides with full data ownership .

- **[ONLYOFFICE Docs](https://github.com/ONLYOFFICE/DocumentServer)**  
  Self-hosted office suite with strong Microsoft Office format compatibility (DOCX, XLSX, PPTX); integrates with Nextcloud via a connector for a Google Docs-like experience with better fidelity for legacy Office files .

- **[OpenProject](https://github.com/opf/openproject)**  
  Comprehensive project management with Gantt charts, dependencies, budgets, and agile boards; the Community edition is free and open source with unlimited users, positioned as a Jira/Asana alternative .

- **[Plane](https://github.com/makeplane/plane)**  
  Modern project management for software teams with issues, cycles, and modules; explicitly positioned as an open-source Jira/Linear alternative, with Docker and Kubernetes deployment options .

- **[AppFlowy](https://github.com/AppFlowy-IO/AppFlowy)**  
  Notion-style workspace with documents, kanban boards, and databases; built with Flutter and Rust for native performance, local-first data storage, and self-hostable backend options .

- **[AFFiNE](https://github.com/toeverything/AFFiNE)**  
  All-in-one workspace combining documents, whiteboards, and databases; a polished Notion alternative with local-first architecture and Docker Compose deployment .

### Additional Strong Open-Source Options

- **Taiga** — Agile project management for Scrum and Kanban teams, with backlog grooming, sprint planning, and burndown charts .
- **Leantime** — Approachable project management for small teams with strategy, milestones, and time tracking .
- **Redmine** — Mature issue tracking with highly configurable workflows, Gantt charts, and wiki; older interface but extremely flexible .
- **Chatto** — Newly open-sourced (AGPL-3.0) self-hosted team chat focused on lightweight resource usage, with end-to-end encrypted voice/video calls .
- **Open-HR** — Early-stage open-source HR/payroll platform positioned as a Deel/Rippling equivalent; roadmap includes global payroll and compliance, though it is not yet production-ready .

**Frameworks for building custom systems**: Combine **Mattermost** or **Rocket.Chat** for team messaging, **Jitsi Meet** for video conferencing, **Nextcloud + ONLYOFFICE** for document collaboration, and **OpenProject** or **Plane** for project management. For organizations pursuing digital sovereignty, **Element/Matrix** provides a decentralized, encrypted communication layer that can coexist with existing Teams or Slack deployments during transition .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Open-source collaboration tools vary in maturity: **Open-HR** is explicitly early-stage with a Q1 2026 launch roadmap and should not be treated as production-ready .
- Self-hosted deployments require infrastructure management, backups, and security hardening; "free" software still incurs operational costs in time and compute.
- Commercial platforms (Slack, Teams, Google Workspace) have extensive feature ecosystems that open-source alternatives may not fully replicate; hybrid or coexistence strategies are common in practice .
- Deel's Slack integration requires specific subscription tiers and JumpCloud connection; verify eligibility before planning workflows around it .

---

**Made for IT administrators, remote team leads, self-hosters, and developers building sovereign, vendor-neutral workplace collaboration stacks.**  
Let's make workplace collaboration more open, interoperable, and user-controlled.
