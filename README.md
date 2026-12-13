# KLONY Frontend

<p align="center"><strong>One Workspace. Connected Intelligence.</strong></p>
<p align="center">A focused AI workspace for conversations, project management, and connected tools.</p>

---

## Tablet Layout Previews

### Profile

<p align="center">
  <img src="docs/images/tablet-profile-preview.svg" alt="KLONY tablet Profile workspace with personal information and account settings" width="100%">
</p>

The tablet Profile preview uses the shared workspace frame for account identity and personal settings. Its sections cover personal information, security, subscription and usage, notifications, preferences, and team management. The theme toggle remains in the shared navigation rail.

### Profile subpage previews

Each Profile section has its own dedicated SVG preview using the same tablet frame and navigation:

- [Security](docs/images/tablet-security-preview.svg) — password, two-factor authentication, active sessions, and device access.
- [Subscription & Usage](docs/images/tablet-subscription-usage-preview.svg) — current plan, AI credits, usage breakdown, limits, and billing.
- [Notifications](docs/images/tablet-notifications-preview.svg) — email delivery and notification categories for security, projects, deployments, and AI agents.
- [Preferences](docs/images/tablet-preferences-preview.svg) — language, time zone, date/time formats, AI defaults, workspace, and accessibility.
- [Team & Members](docs/images/tablet-team-members-preview.svg) — workspace members, roles, pending invitations, and access management.

These are illustrative design previews. Example sessions, usage values, member names, and notification states are not live account data.

### Chat

<p align="center">
  <img src="docs/images/tablet-chat-preview.svg" alt="KLONY tablet Chat layout with Profile, Chat, Projects, and Plugins navigation" width="100%">
</p>

The tablet Chat preview uses the shared KLONY workspace frame: a compact navigation rail, a searchable conversation sidebar, and a focused conversation area. It uses a deep-black background, warm yellow accents, and no right-side information panel.

### Projects

<p align="center">
  <img src="docs/images/tablet-projects-preview.svg" alt="KLONY tablet Projects layout with project list, overview, resources, and recent activity" width="100%">
</p>

The tablet Projects preview reuses the same navigation rail, sidebar dimensions, typography, colors, spacing, and content frame as Chat. Only the contextual sidebar and main content change. The Projects workspace is intended to manage web applications, DApps, mobile applications, and backend services.

### Plugins

<p align="center">
  <img src="docs/images/tablet-plugins-preview.svg" alt="KLONY tablet Plugins integration hub with connected services, available integrations, and permission management" width="100%">
</p>

The tablet Plugins preview uses the same shared workspace frame. Plugins is the global integrations hub for connecting services such as WhatsApp, Telegram, Gmail, GitHub, Google Drive, and other tools. Connected services can be made available to Chat, AI agents, and Projects according to their granted permissions.

> These SVG files are design previews, not screenshots of a running application.

## Main Navigation

| Navigation item | Purpose |
|---|---|
| Profile | Account identity, personal information, security, subscription, usage, and account preferences |
| Chat | AI conversations, chat history, and agent selection |
| Projects | Manage applications and services, including source code, domains, hosting, deployments, and project operations |
| Plugins | Browse, connect, and manage external integrations |
| Settings | Application preferences and configuration |

Settings and the theme toggle are placed at the bottom of the navigation rail.

## Profile Workspace

Profile is the account and personal-settings center. It includes:

- **Personal Information** — avatar, display name, username, email address, website, and bio.
- **Security** — password, two-factor authentication, and active sessions.
- **Subscription & Usage** — current plan, AI usage, and billing history.
- **Notifications** — email and workspace notification preferences.
- **Preferences** — language, regional settings, and appearance preferences. The global theme toggle remains in the shared navigation rail.
- **Team & Members** — workspace members, roles, and access management.

The profile preview uses illustrative account details and does not represent live account data. These are planned workspace capabilities; their presence in the design does not imply that the underlying features are already implemented.

## Plugins Workspace

Plugins is the global integration center for connecting and managing external services. It includes:

- **All Integrations** — browse connected and available services.
- **Connected** — review active connections and their status.
- **Available** — discover services that can be connected.
- **Manage Accounts** — reconnect or disconnect accounts and review access.
- **Permissions** — configure the access granted to each integration, such as read, send, manage, or write, where supported by the provider.

Authentication is provider-specific. Depending on the service, a connection may use OAuth, a bot token, a QR-based flow, or another supported authorization method. Integrations should follow least-privilege access and allow users to revoke access. A connected integration may be shared with Chat, AI agents, and Projects only within its granted permissions.

These are planned workspace capabilities; their presence in the design does not imply that the underlying integrations are already implemented.

## Projects Workspace

Projects provides a dedicated workspace for each application or service created by the user. The tablet layout keeps the same two-panel structure as Chat: the shared navigation rail, a contextual Projects sidebar, and a flexible main content area.

Project management areas include:

- **Overview** — project status and a summary of connected resources.
- **Source Code** — GitHub repository and source-code connection.
- **Domains & SSL** — domain, DNS, subdomain, and certificate management.
- **Hosting & VPS** — connect hosting infrastructure and VPS instances.
- **Deployments** — build, deploy, release, and rollback workflows.
- **Environment** — environment variables and application configuration.
- **Database** — project database resources.
- **Monitoring** — service health, resource usage, uptime, logs, and errors.
- **Backups** — backup and restore management.
- **Recent Activity** — a chronological view of project operations.

These are planned workspace capabilities; their presence in the design does not imply that the underlying integrations are already implemented.

## Layout Specification

The canonical layout configuration is maintained in [docs/design/klony-layout.json](docs/design/klony-layout.json).

| Area | Specification |
|---|---|
| Navigation rail | 76px, fixed on the left |
| Contextual sidebar | 330px; contains chat history or the project list |
| Main content | Flexible width, occupies the remaining space |
| Main header | 66px |
| Theme | Deep black with warm yellow accents |
| Right panel | None |
| Desktop | Navigation rail, contextual sidebar, and main content |
| Tablet landscape | Shared navigation rail and contextual sidebar; sidebar can collapse when space is constrained |
| Tablet portrait | Shared navigation rail with a collapsible contextual sidebar |
| Mobile | Single active panel with contextual navigation |

Profile, Chat, Projects, and Plugins share the same design tokens and structural dimensions to keep navigation and workspace transitions consistent.

## Core Chat Features

- Conversation list grouped by date.
- Search and new-chat actions.
- Streaming assistant responses.
- Image and file attachments.
- Multiline message composer.
- Copy, like, dislike, and branch message actions.
- Theme toggle and profile access.

## Planned Technology

| Layer | Technology |
|---|---|
| Frontend | React, Vite, TypeScript |
| Styling | CSS |
| Backend integration | REST API |
| Realtime communication | WebSocket |

These are planned choices and may evolve during implementation.

## Project Structure

```text
klony-repositery/
├── docs/
│   ├── design/
│   │   └── klony-layout.json
│   └── images/
│       ├── tablet-profile-preview.svg
│       ├── tablet-security-preview.svg
│       ├── tablet-subscription-usage-preview.svg
│       ├── tablet-notifications-preview.svg
│       ├── tablet-preferences-preview.svg
│       ├── tablet-team-members-preview.svg
│       ├── tablet-chat-preview.svg
│       └── tablet-projects-preview.svg
└── README.md
```

## Development Status

- [x] Shared navigation and workspace design specification
- [x] Shared design tokens for Profile, Chat, Projects, and Plugins
- [x] Responsive behavior defined for desktop and tablet
- [x] Tablet Profile layout SVG preview
- [x] Profile account workspace documented
- [x] Tablet Security layout SVG preview
- [x] Tablet Subscription & Usage layout SVG preview
- [x] Tablet Notifications layout SVG preview
- [x] Tablet Preferences layout SVG preview
- [x] Tablet Team & Members layout SVG preview
- [x] Tablet Chat layout SVG preview
- [x] Tablet Projects layout SVG preview
- [x] Tablet Plugins layout SVG preview
- [x] Plugins integration hub documented
- [x] Projects navigation and workspace documented
- [ ] React + Vite application scaffold
- [ ] Navigation and contextual sidebars
- [ ] Conversation view and message composer
- [ ] Projects workspace and project detail views
- [ ] Streaming API integration
- [ ] WebSocket connection
- [ ] Responsive interaction testing

---

<p align="center"><strong>KLONY</strong><br />One Workspace. Connected Intelligence.</p>
