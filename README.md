# KLONY Frontend

<p align="center"><strong>One Workspace. Connected Intelligence.</strong></p>
<p align="center">A focused AI workspace for conversations, workflows, and connected tools.</p>

---

## Tablet Layout Preview

<p align="center">
  <img src="docs/images/tablet-chat-preview.svg" alt="KLONY tablet chat layout — dark workspace with Profile, Chat, Workflow, and Plugin navigation" width="100%">
</p>

This preview documents the KLONY chat experience on tablet-sized screens. It combines a compact navigation rail, searchable chat history, and a focused conversation area. The interface uses a deep-black background with warm yellow accents. There is no right-side information panel.

> This SVG is a design preview, not a screenshot of a running application.

## Main Navigation

| Navigation item | Purpose |
|---|---|
| Profile | Account identity, avatar, and personal preferences |
| Chat | AI conversations, chat history, and agent selection |
| Workflow | Visual automation builder for connecting agents and tools |
| Plugin | Browse, connect, and manage external integrations |
| Settings | Application preferences and configuration |

Settings and the theme toggle are placed at the bottom of the navigation rail.

## Layout Specification

The canonical layout configuration is maintained in [docs/design/klony-layout.json](docs/design/klony-layout.json).

| Area | Specification |
|---|---|
| Navigation rail | 76px, fixed on the left |
| Chat sidebar | 330px, conversation search and history |
| Conversation | Flexible width, occupies remaining space |
| Conversation header | 66px |
| Theme | Deep black with yellow accents |
| Right panel | Removed |
| Desktop | Navigation rail, chat sidebar, and conversation |
| Tablet | Collapsible chat sidebar |
| Mobile | Single active panel |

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
│       └── tablet-chat-preview.svg
└── README.md
```

## Development Status

- [x] Initial two-panel layout specification
- [x] Responsive behavior defined
- [x] Tablet chat layout SVG preview
- [ ] React + Vite application scaffold
- [ ] Navigation and chat sidebar
- [ ] Conversation view and message composer
- [ ] Streaming API integration
- [ ] WebSocket connection
- [ ] Responsive interaction testing

---

<p align="center"><strong>KLONY</strong><br />One Workspace. Connected Intelligence.</p>
