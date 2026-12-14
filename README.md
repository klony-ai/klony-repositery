# KLONY Frontend

<p align="center"><strong>One Workspace. Connected Intelligence.</strong></p>
<p align="center">A focused AI workspace for conversations, project management, and connected tools.</p>

## KLONY AI Civilization

KLONY is also being explored as a persistent autonomous AI civilization: agents can develop through learning, memory, relationships, adoption, resource management, and digital generations.

The project is currently at the **concept and documentation stage**. No civilization runtime or agent lifecycle implementation is implied yet.

- [Read the AI Civilization concept](docs/ai-civilization/CONCEPT.md)

---

## Official KLONY Brand Logo

The original KLONY mark supplied for this project is stored as a reusable vector asset. It is used in the workspace SVG previews so the mobile and tablet concepts share the same brand identity.

<p align="center">
  <img src="assets/klony-logo.svg" alt="Official KLONY logo mark" width="120">
</p>

- Source asset: [assets/klony-logo.svg](assets/klony-logo.svg)
- Logo colors: charcoal `#2F2E2D` and warm gold `#D3B06F`.
- The logo is embedded as vector paths in the SVG previews so they do not depend on an external image URL when rendered.

## Tablet Layout Previews

### Profile

<p align="center">
  <img src="profile/images/personal-information.svg" alt="KLONY Profile Personal Information tablet preview" width="100%">
</p>

Profile has a dedicated documentation area containing all six Profile screens, their SVG previews, and design specifications.

- [Open Profile documentation](profile/README.md)

### Chat

<p align="center">
  <img src="docs/images/tablet-chat-preview.svg" alt="KLONY tablet Chat layout with Profile, Chat, Projects, and Plugins navigation" width="100%">
</p>

The tablet Chat preview uses the shared KLONY workspace frame: a compact navigation rail, a searchable conversation sidebar, and a focused conversation area. It uses a deep-black background, warm yellow accents, and no right-side information panel. The Chat header's three-dot menu opens a compact Chat Management popover for creating, finding, pinning, and archiving conversations, with a destructive clear-all action protected by confirmation. [View the Chat header menu preview](docs/images/chat-header-menu.svg).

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

## Mobile Chat Workspace

The mobile Chat design is a phone-specific layout, not a scaled-down tablet workspace. The curved KLONY navigation rail appears on Chat List. When a conversation opens, the rail is hidden and the conversation uses the full phone width.

<p align="center">
  <img src="docs/images/mobile-chat-preview.svg" alt="KLONY mobile Chat screens showing the conversation list and an active conversation with a curved left navigation rail" width="82%">
</p>

Mobile Chat design details:

- **Curved left navigation rail** — a compact 64px rail is visible on Chat List and hidden on Active Conversation.
- **KLONY color system** — deep black surfaces, warm ivory text, muted neutral borders, and the existing warm yellow accent `#F2C94C`; no separate mobile palette is introduced.
- **Chat List** — New Chat, Search, All, Pinned, Archived, and date-grouped conversation history.
- **Active Conversation** — the global navigation rail is hidden to provide a full-screen conversation; the header back action returns to Chat List and restores its previous scroll position.
- **Composer** — multiline input with attachment, voice input, and yellow send action.
- **Phone behavior** — content uses the remaining viewport width and respects device safe areas.

The canonical phone layout is defined in `mobile.chat` in [docs/design/klony-layout.json](docs/design/klony-layout.json). The SVG is a design preview only; it does not imply that the mobile interface or its interactions are implemented.

## Mobile Profile, Projects & Plugins

The phone layouts for Profile, Projects, and Plugins follow the same navigation behavior as Mobile Chat: the curved left navigation rail appears on each module's overview/list screen. Opening a section, project, or integration hides the global rail and opens a full-screen detail view. The detail header's Back action returns to the previous overview and restores its scroll position.

### Profile

<p align="center"><img src="docs/images/mobile-profile-preview.svg" alt="KLONY mobile Profile overview and full-screen Security detail" width="82%"></p>

The Profile overview contains the account summary and six account sections: Personal Information, Security, Subscription & Usage, Notifications, Preferences, and Team & Members. Selecting a section opens it full-screen.

### Projects

<p align="center"><img src="docs/images/mobile-projects-preview.svg" alt="KLONY mobile Projects list and full-screen project detail" width="82%"></p>

The Projects overview contains search, New Project, and the project list with type and status. Selecting a project opens its full-screen overview and resources, including source code, domains, deployments, and hosting.

### Plugins

<p align="center"><img src="docs/images/mobile-plugins-preview.svg" alt="KLONY mobile Plugins directory and full-screen integration detail" width="82%"></p>

The Plugins directory contains search and All, Connected, and Available filters. Selecting an integration opens a full-screen detail view for connection status, permissions, and connection management.

All three mobile layouts reuse the tablet design tokens: deep black surfaces, warm ivory text, neutral borders, and warm yellow `#F2C94C`. These are static design previews and specifications, not evidence that the mobile application interactions are implemented.

Canonical specifications are defined under `mobile.profile`, `mobile.projects`, and `mobile.plugins` in [docs/design/klony-layout.json](docs/design/klony-layout.json).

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

## Chat Header Menu

The three-dot menu in the Chat conversation header is dedicated to conversation-list management. Its compact popover includes:

- **New Chat** — start a fresh conversation.
- **Search Chats** — find a conversation by its content or title.
- **Pinned Chats** — access conversations the user has pinned.
- **Archived Chats** — review and restore archived conversations.
- **Chat Folders** — organize conversations into folders; planned for a later iteration.
- **Delete All Chats** — remove conversation history after an explicit confirmation.

The menu follows the shared black-and-warm-yellow design system. The SVG is a design preview; it does not imply that these menu actions are implemented in the application.

<p align="center">
  <img src="docs/images/chat-header-menu.svg" alt="KLONY Chat header three-dot menu with conversation management actions" width="82%">
</p>

The canonical menu specification is included in `tablet.chat.main.header.moreMenu` in [docs/design/klony-layout.json](docs/design/klony-layout.json).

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
│       ├── tablet-chat-preview.svg
│       ├── tablet-projects-preview.svg
│       └── tablet-plugins-preview.svg
├── profile/
│   ├── README.md
│   └── images/
│       ├── personal-information.svg
│       ├── security.svg
│       ├── subscription-usage.svg
│       ├── notifications.svg
│       ├── preferences.svg
│       └── team-members.svg
└── README.md
```

## Development Status

- [x] Shared navigation and workspace design specification
- [x] Shared design tokens for Profile, Chat, Projects, and Plugins
- [x] Responsive behavior defined for desktop and tablet
- [x] Tablet Profile layout SVG preview
- [x] Profile documentation separated into `profile/README.md`
- [x] Six dedicated Profile tablet SVG previews documented
- [x] Tablet Chat layout SVG preview\n- [x] Mobile Chat layout SVG preview and phone-specific JSON specification\n- [x] Mobile Profile, Projects, and Plugins SVG previews and JSON specifications\n- [x] Full-screen mobile conversation state with hidden navigation rail\n- [x] Chat header conversation-management menu SVG preview\n- [x] Chat header menu specification and README documentation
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
