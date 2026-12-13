# KLONY Frontend

<p align="center"><strong>One Workspace. Connected Intelligence.</strong></p>
<p align="center">A focused two-panel workspace for communicating with AI agents.</p>

---

## Interface Preview

The layout uses three functional areas: a compact navigation rail, a conversation sidebar, and the main conversation workspace. There is no right-side information panel.

~~~text
┌──────┬────────────────────────────┬──────────────────────────────────────────────┐
│      │                            │                                              │
│  K   │  KLONY                     │  Conversation title              Delete  ⋯  │
│      │                            ├──────────────────────────────────────────────┤
│  ◫   │  Search chats...       ＋  │                                              │
│      │                            │                 KLONY AI                     │
│  ◉   │  TODAY                     │                                              │
│      │  ┌──────────────────────┐  │  Welcome. What would you like to work on?    │
│  ◈   │  │ Explore NFT industry │  │                                              │
│      │  │ NFT stands for...    │  │                                              │
│  ⚙   │  └──────────────────────┘  │                         YOU                  │
│      │                            │                                              │
│      │  YESTERDAY                 │  Show me some NFT examples.                  │
│      │  AI Help                   │                                              │
│      │  Web3 Platform             │                 KLONY AI                     │
│      │                            │  Here are a few examples...                  │
│      │                            │                                              │
│      │                            ├──────────────────────────────────────────────┤
│      │                            │  ＋  Type a message...                  ➤    │
│  ◐   │  Clear all chats           │                                              │
│  ●   │                            │                                              │
└──────┴────────────────────────────┴──────────────────────────────────────────────┘
  58px          280px                         Flexible
~~~

> Conceptual wireframe only. The final interface will be implemented in React and refined during development.

## Layout Specification

The canonical layout configuration is maintained in [docs/design/klony-layout.json](docs/design/klony-layout.json).

| Area | Specification |
|---|---|
| Navigation rail | 58px, fixed on the left |
| Chat sidebar | 280px, conversation search and history |
| Conversation | Flexible width, occupies remaining space |
| Conversation header | 56px |
| Theme | Dark |
| Right panel | Removed |
| Desktop | Two-panel workspace plus navigation rail |
| Tablet | Collapsible chat sidebar |
| Mobile | Single active panel |

## Core Interface Features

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

~~~text
klony-repositery/
├── docs/
│   └── design/
│       └── klony-layout.json
└── README.md
~~~

## Development Status

- [x] Initial two-panel layout specification
- [x] Responsive behavior defined
- [x] Frontend README and wireframe
- [ ] React + Vite application scaffold
- [ ] Navigation and chat sidebar
- [ ] Conversation view and message composer
- [ ] Streaming API integration
- [ ] WebSocket connection
- [ ] Responsive interaction testing

---

<p align="center"><strong>KLONY</strong><br />One Workspace. Connected Intelligence.</p>
