# Awesome-Workplace-Collaboration-Plugins

## Top Workplace Collaboration Plugins Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Team Chat, Video Conferencing, Project Management & Document Collaboration*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Workplace Collaboration Plugins**. These tools power team communication, real-time document editing, video meetings, and project tracking—the connective tissue of modern distributed work. The category spans from all-in-one suites (Slack, Teams, Google Workspace) to focused tools (Zoom, Notion, Linear) and their self-hosted, privacy-respecting equivalents.



**Examples** include Slack, Microsoft Teams, Google Workspace, Zoom, Notion, Asana, Jira, Linear, Rippling, Deel (and its Slack/Google Workspace plugins), and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting team chat, video conferencing, project management, and document collaboration—ideal for organizations prioritizing data sovereignty, homelab operators, and developers building vendor-neutral workplace stacks without per-seat SaaS lock-in.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global team and workplace collaboration software market is estimated at **$31B–$45B in 2026** (or **$69B–$74B+** across broader enterprise collaboration and digital workplace suites), growing at roughly **10%–12% CAGR**. Structurally, the market is **concentrated at the top yet moderately-to-highly fragmented across the broader ecosystem**: hyperscale suites (Microsoft Teams, Google Workspace, Slack, Zoom) dominate core enterprise messaging and video, while specialized point solutions and plugin ecosystems compete intensely across project tracking, wikis, whiteboards, and HR/IT workflow automation.



## SaaS/Hosted Platforms

| Product | Description & Workplace Plugin Ecosystem | Starting Paid Tier Pricing | Free Tier / Trial Limits | Company Size (Valuation / Annual Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Workspace](https://workspace.google.com/)** | Cloud productivity suite (Docs, Sheets, Slides, Meet, Drive) with real-time collaboration and a third-party add-on marketplace. | **Business Starter:** $7.00/user/mo (annual) or $8.40/user/mo (monthly) | **14-day free trial:** Up to 10 users (payment method required); full features of selected edition (Starter caps at 30 GB storage/user and 100-participant Meet) | **~$3.63T market cap** (Alphabet; ~$402.8B FY2025 revenue) |
| **[Microsoft Teams](https://www.microsoft.com/en-us/microsoft-teams/)** | Microsoft 365-integrated collaboration hub combining chat, video meetings, file storage, and enterprise app integrations. | **Teams Essentials:** $4.00/user/mo (annual); **M365 Business Basic:** $7.00/user/mo (annual) | **Free forever (Teams Free):** Group meetings capped at 60 minutes and 100 participants, 5 GB cloud storage/user, no meeting recording or live captions | **~$3.60T market cap** (Microsoft; ~$331.8B FY2026 revenue) |
| **[Slack](https://slack.com/)** | Channel-based team messaging platform with an extensive app directory, workflow builder, and huddles; Deel offers an app access request plugin for Slack. | **Pro:** $7.25/user/mo (annual) or $8.75/user/mo (monthly) | **Free forever:** 90-day message/file history, max 10 third-party app integrations, 1-to-1 huddles and Slack Connect only, no Workflow Builder | **~$250B–$260B parent market cap** / **$27.7B acquisition** (Salesforce ~$41.5B FY2026 rev.; ~$1.5B+ est. Slack ARR) |
| **[Jira](https://www.atlassian.com/software/jira)** | Issue and project tracking for software teams with agile boards, backlogs, and an extensive Atlassian Marketplace plugin ecosystem. | **Standard:** $7.91/user/mo (monthly, ~$6.52/user/mo annual equivalent for small teams) | **Free forever:** Up to 10 users, 2 GB storage, 150 automation runs/month, basic roadmaps (no advanced permissions/audit logs; 7-day Standard trial on adding 11th user) | **~$45B market cap** (Atlassian; ~$6.57B FY2026 revenue) |
| **[Zoom](https://zoom.us/)** | Enterprise video conferencing, webinars, rooms, and phone with a large marketplace of scheduling and collaboration plugins. | **Pro:** $14.16/host/mo (annual) or $16.99/host/mo (monthly) | **Free forever (Basic):** 40-minute cap on group meetings (3+ participants), up to 100 participants, local recording only (no cloud recording) | **~$32B market cap** (~$4.87B FY2026 revenue) |
| **[Deel](https://www.deel.com/)** | Global HR, payroll, and access management platform with Slack and Google Workspace plugins for automated app provisioning. | **Deel HR Core:** $5.00/employee/mo (Contractors from $49/mo; EOR from $599/mo) | **Live demo evaluation only:** No free-forever plan or self-serve free trial on current public pricing (legacy 200-seat free HRIS tier discontinued) | **$17.3B valuation** (~$1.5B+ ARR) |
| **[Rippling](https://www.rippling.com/)** | Unified HR, IT, and finance platform managing employee lifecycle, device provisioning, and SaaS app access governance. | **Core Platform:** Starts at $8.00/employee/mo base (+ modular per-employee add-ons) | **14-day free trial (Rippling IT module only):** Covers device/app management; eligible VC-backed startups get up to 6 months free via Startup Stack (core HR/Payroll via live demo) | **$16.8B valuation** (~$1.0B+ ARR) |
| **[Notion](https://www.notion.so/)** | All-in-one connected workspace combining docs, databases, wikis, and project boards with API and integration ecosystem. | **Plus:** $10.00/member/mo (annual) or $12.00/member/mo (monthly) | **Free forever:** Unlimited blocks for 1 user; workspaces with 2+ members capped at 1,000 blocks, 5 MB max file upload, 7-day page history, and 10 guests | **$11.0B valuation** (~$865M est. ARR) |
| **[Linear](https://linear.app/)** | High-speed, keyboard-first issue tracking and product planning platform with Slack, GitHub, and workflow integrations. | **Basic:** $10.00/user/mo (annual) or $12.00/user/mo (monthly) | **Free forever:** Unlimited members, capped at 2 teams, 250 non-archived issues, and 10 MB file uploads | **$2.5B valuation** (~$100M+ ARR) |
| **[Asana](https://asana.com/)** | Project and task management platform with timelines, portfolios, and workflow automation; integrates with Deel via Zapier. | **Starter:** $10.99/user/mo (annual) or $13.49/user/mo (monthly) | **Free forever (Personal):** Capped at 2 users, 100 MB max file size, unlimited tasks/projects (no Timeline/Gantt, custom fields, or automations; 7-day paid trials) | **~$2.2B market cap** (~$790.8M FY2026 revenue) |



## Open-Source GitHub Projects

All open-source repositories below are sorted by GitHub star count (descending). Click any star badge to view the repository's stargazers.

- **[n8n](https://github.com/n8n-io/n8n)** [![GitHub stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Fair-code workflow automation and plugin orchestration platform with 400+ integrations connecting Slack, Notion, Jira, Google Workspace, and self-hosted tools.

- **[Excalidraw](https://github.com/excalidraw/excalidraw)** [![GitHub stars](https://img.shields.io/github/stars/excalidraw/excalidraw?style=social&color=white)](https://github.com/excalidraw/excalidraw/stargazers)  
  Virtual collaborative whiteboard for real-time diagramming and team brainstorming, widely embedded as a plugin inside Notion, Obsidian, Nextcloud, and Mattermost.

- **[Syncthing](https://github.com/syncthing/syncthing)** [![GitHub stars](https://img.shields.io/github/stars/syncthing/syncthing?style=social&color=white)](https://github.com/syncthing/syncthing/stargazers)  
  Continuous peer-to-peer file synchronization across team devices without central cloud lock-in or third-party storage servers.

- **[AFFiNE](https://github.com/toeverything/AFFiNE)** [![GitHub stars](https://img.shields.io/github/stars/toeverything/AFFiNE?style=social&color=white)](https://github.com/toeverything/AFFiNE/stargazers)  
  All-in-one workspace combining documents, whiteboards, and databases; a polished Notion and Miro alternative with local-first architecture and Docker Compose deployment.

- **[AppFlowy](https://github.com/AppFlowy-IO/AppFlowy)** [![GitHub stars](https://img.shields.io/github/stars/AppFlowy-IO/AppFlowy?style=social&color=white)](https://github.com/AppFlowy-IO/AppFlowy/stargazers)  
  Notion-style workspace with documents, kanban boards, and databases; built with Flutter and Rust for native performance, local-first storage, and self-hostable sync.

- **[Plane](https://github.com/makeplane/plane)** [![GitHub stars](https://img.shields.io/github/stars/makeplane/plane?style=social&color=white)](https://github.com/makeplane/plane/stargazers)  
  Modern project management for software teams with issues, cycles, modules, and pages; positioned as an open-source Jira and Linear alternative with Docker and Kubernetes deployment.

- **[Discourse](https://github.com/discourse/discourse)** [![GitHub stars](https://img.shields.io/github/stars/discourse/discourse?style=social&color=white)](https://github.com/discourse/discourse/stargazers)  
  Open-source asynchronous team discussion, internal forum, and knowledge-sharing platform featuring a rich plugin architecture and Slack/SSO integrations.

- **[Rocket.Chat](https://github.com/RocketChat/Rocket.Chat)** [![GitHub stars](https://img.shields.io/github/stars/RocketChat/Rocket.Chat?style=social&color=white)](https://github.com/RocketChat/Rocket.Chat/stargazers)  
  Open-source team communication platform with channels, voice/video calls, and marketplace apps; supports Matrix federation and is widely used in sovereign deployments.

- **[Outline](https://github.com/outline/outline)** [![GitHub stars](https://img.shields.io/github/stars/outline/outline?style=social&color=white)](https://github.com/outline/outline/stargazers)  
  Fast, real-time collaborative team wiki and knowledge base with Markdown support, Slack unfurling/search plugins, and SSO authentication.

- **[Mattermost](https://github.com/mattermost/mattermost)** [![GitHub stars](https://img.shields.io/github/stars/mattermost/mattermost?style=social&color=white)](https://github.com/mattermost/mattermost/stargazers)  
  Self-hosted Slack alternative with channels, playbooks, file sharing, and extensive bot/webhook/plugin support for engineering and DevSecOps teams.

- **[Nextcloud Server](https://github.com/nextcloud/server)** [![GitHub stars](https://img.shields.io/github/stars/nextcloud/server?style=social&color=white)](https://github.com/nextcloud/server/stargazers)  
  Self-hosted content collaboration hub with an App Store of 400+ workplace plugins covering files, calendar, mail, video calls, kanban boards, and office editing.

- **[Jitsi Meet](https://github.com/jitsi/jitsi-meet)** [![GitHub stars](https://img.shields.io/github/stars/jitsi/jitsi-meet?style=social&color=white)](https://github.com/jitsi/jitsi-meet/stargazers)  
  Fully open-source video conferencing with screen sharing, recording, and dial-in; deployable with Docker and embeddable as a privacy-respecting Zoom alternative.

- **[Huly](https://github.com/hcengineering/platform)** [![GitHub stars](https://img.shields.io/github/stars/hcengineering/platform?style=social&color=white)](https://github.com/hcengineering/platform/stargazers)  
  All-in-one open-source workplace platform unifying team chat, docs, issue tracking, and HR/CRM workflows as a self-hosted alternative to Linear, Jira, Slack, and Notion.

- **[Focalboard](https://github.com/mattermost-community/focalboard)** [![GitHub stars](https://img.shields.io/github/stars/mattermost-community/focalboard?style=social&color=white)](https://github.com/mattermost-community/focalboard/stargazers)  
  Open-source, self-hosted project management and kanban workspace alternative to Trello, Notion, and Asana, originally built as a Mattermost plugin and standalone app.

- **[Zulip](https://github.com/zulip/zulip)** [![GitHub stars](https://img.shields.io/github/stars/zulip/zulip?style=social&color=white)](https://github.com/zulip/zulip/stargazers)  
  Threaded team chat with topic-based organization; offers full functionality in its open-source edition with extensive bot and webhook integrations.

- **[Docmost](https://github.com/docmost/docmost)** [![GitHub stars](https://img.shields.io/github/stars/docmost/docmost?style=social&color=white)](https://github.com/docmost/docmost/stargazers)  
  Open-source collaborative wiki and documentation software with real-time editing, spaces, diagrams, and permissions as an alternative to Confluence and Notion.

- **[LiveKit](https://github.com/livekit/livekit)** [![GitHub stars](https://img.shields.io/github/stars/livekit/livekit?style=social&color=white)](https://github.com/livekit/livekit/stargazers)  
  Open-source WebRTC real-time audio and video stack powering modern self-hosted team huddles, conferencing tools, and AI meeting assistants.

- **[WeKan](https://github.com/wekan/wekan)** [![GitHub stars](https://img.shields.io/github/stars/wekan/wekan?style=social&color=white)](https://github.com/wekan/wekan/stargazers)  
  Open-source collaborative kanban board with swimlanes, granular RBAC, and webhook integrations for self-hosted task management.

- **[Etherpad](https://github.com/ether/etherpad)** [![GitHub stars](https://img.shields.io/github/stars/ether/etherpad?style=social&color=white)](https://github.com/ether/etherpad/stargazers)  
  Real-time collaborative document editor with a mature plugin ecosystem for inline comments, export formats, authentication, and embeddable team pads.

- **[OpenProject](https://github.com/opf/openproject)** [![GitHub stars](https://img.shields.io/github/stars/opf/openproject?style=social&color=white)](https://github.com/opf/openproject/stargazers)  
  Comprehensive project management with Gantt charts, dependencies, budgets, and agile boards; the Community edition is free and open source with unlimited users.

- **[Element (Matrix)](https://github.com/element-hq/element-web)** [![GitHub stars](https://img.shields.io/github/stars/element-hq/element-web?style=social&color=white)](https://github.com/element-hq/element-web/stargazers)  
  Web client for the Matrix decentralized messaging protocol; used by the European Commission for 40,000+ employees for sovereign, end-to-end encrypted communication.

- **[Leantime](https://github.com/Leantime/leantime)** [![GitHub stars](https://img.shields.io/github/stars/Leantime/leantime?style=social&color=white)](https://github.com/Leantime/leantime/stargazers)  
  Approachable, goals-focused project management for small teams with strategy boards, milestones, and time tracking.

- **[BigBlueButton](https://github.com/bigbluebutton/bigbluebutton)** [![GitHub stars](https://img.shields.io/github/stars/bigbluebutton/bigbluebutton?style=social&color=white)](https://github.com/bigbluebutton/bigbluebutton/stargazers)  
  Web conferencing system purpose-built for virtual training and online learning, with breakout rooms, polling, and Canvas/Moodle LMS plugins.

- **[Frappe HRMS](https://github.com/frappe/hrms)** [![GitHub stars](https://img.shields.io/github/stars/frappe/hrms?style=social&color=white)](https://github.com/frappe/hrms/stargazers)  
  Open-source HR and payroll software covering onboarding, leave management, expense claims, and workforce workflows as a self-hosted Deel/Rippling alternative.

- **[CryptPad](https://github.com/cryptpad/cryptpad)** [![GitHub stars](https://img.shields.io/github/stars/cryptpad/cryptpad?style=social&color=white)](https://github.com/cryptpad/cryptpad/stargazers)  
  Zero-knowledge, end-to-end encrypted collaborative office suite supporting rich text docs, spreadsheets, kanban boards, and whiteboards.

- **[HedgeDoc](https://github.com/hedgedoc/hedgedoc)** [![GitHub stars](https://img.shields.io/github/stars/hedgedoc/hedgedoc?style=social&color=white)](https://github.com/hedgedoc/hedgedoc/stargazers)  
  Open-source, real-time collaborative Markdown notes and presentation platform for engineering and documentation workflows.

- **[ONLYOFFICE Docs](https://github.com/ONLYOFFICE/DocumentServer)** [![GitHub stars](https://img.shields.io/github/stars/ONLYOFFICE/DocumentServer?style=social&color=white)](https://github.com/ONLYOFFICE/DocumentServer/stargazers)  
  Self-hosted office suite with strong DOCX/XLSX/PPTX compatibility; integrates with Nextcloud, ownCloud, and Mattermost via connector plugins.

- **[HumHub](https://github.com/humhub/humhub)** [![GitHub stars](https://img.shields.io/github/stars/humhub/humhub?style=social&color=white)](https://github.com/humhub/humhub/stargazers)  
  Modular open-source enterprise social intranet and team collaboration portal extendable with marketplace modules and plugins.

- **[Redmine](https://github.com/redmine/redmine)** [![GitHub stars](https://img.shields.io/github/stars/redmine/redmine?style=social&color=white)](https://github.com/redmine/redmine/stargazers)  
  Mature issue tracking and project wiki platform with highly configurable workflows, Gantt charts, and hundreds of third-party plugins.

- **[WorkAdventure](https://github.com/workadventure/workadventure)** [![GitHub stars](https://img.shields.io/github/stars/workadventure/workadventure?style=social&color=white)](https://github.com/workadventure/workadventure/stargazers)  
  Open-source virtual office and spatial collaboration environment integrating proximity video huddles, Jitsi rooms, and collaborative whiteboards.

- **[Element Synapse](https://github.com/element-hq/synapse)** [![GitHub stars](https://img.shields.io/github/stars/element-hq/synapse?style=social&color=white)](https://github.com/element-hq/synapse/stargazers)  
  Reference Matrix homeserver enabling federated, self-hosted encrypted team chat and bidirectional Slack/Teams/IRC bridge plugins.

- **[Collabora Online](https://github.com/CollaboraOnline/online)** [![GitHub stars](https://img.shields.io/github/stars/CollaboraOnline/online?style=social&color=white)](https://github.com/CollaboraOnline/online/stargazers)  
  LibreOffice-powered collaborative online office suite providing WOPI-based real-time editing of documents, spreadsheets, and slides.

- **[Chatto](https://github.com/chattocorp/chatto)** [![GitHub stars](https://img.shields.io/github/stars/chattocorp/chatto?style=social&color=white)](https://github.com/chattocorp/chatto/stargazers)  
  Lightweight AGPL-3.0 self-hosted team and group chat application with real-time messaging and LiveKit-powered voice/video calls.

- **[Nextcloud Talk](https://github.com/nextcloud/spreed)** [![GitHub stars](https://img.shields.io/github/stars/nextcloud/spreed?style=social&color=white)](https://github.com/nextcloud/spreed/stargazers)  
  Native chat, screen sharing, and audio/video conferencing plugin for Nextcloud Server with full on-premises data control.

- **[ownCloud Infinite Scale](https://github.com/owncloud/ocis)** [![GitHub stars](https://img.shields.io/github/stars/owncloud/ocis?style=social&color=white)](https://github.com/owncloud/ocis/stargazers)  
  High-performance Go-based self-hosted file sharing and workplace collaboration backend with WOPI collaborative editing support.

- **[Horilla](https://github.com/horilla/horilla-hr)** [![GitHub stars](https://img.shields.io/github/stars/horilla/horilla-hr?style=social&color=white)](https://github.com/horilla/horilla-hr/stargazers)  
  Free, open-source HRMS and payroll software covering recruitment, attendance, leave management, and employee lifecycle tracking.

- **[Nextcloud Deck](https://github.com/nextcloud/deck)** [![GitHub stars](https://img.shields.io/github/stars/nextcloud/deck?style=social&color=white)](https://github.com/nextcloud/deck/stargazers)  
  Trello-style kanban project and personal task management plugin built directly for Nextcloud teams.

- **[Taiga](https://github.com/taigaio/taiga-back)** [![GitHub stars](https://img.shields.io/github/stars/taigaio/taiga-back?style=social&color=white)](https://github.com/taigaio/taiga-back/stargazers)  
  Agile project management platform for Scrum and Kanban teams featuring backlog grooming, sprint planning, and burndown charts.

- **[Nextcloud Office (Richdocuments)](https://github.com/nextcloud/richdocuments)** [![GitHub stars](https://img.shields.io/github/stars/nextcloud/richdocuments?style=social&color=white)](https://github.com/nextcloud/richdocuments/stargazers)  
  Official Nextcloud integration plugin connecting Collabora Online for real-time collaborative docs, sheets, and slides inside Nextcloud.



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
