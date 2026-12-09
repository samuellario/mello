# Agent dashboard

React single-page application used by support agents and admins.

## Screens

- Login
- Conversation queue ranked by urgency (real time)
- Conversation view with chat and AI assistant panel (classification, confidence, suggested reply: accept / edit / discard)
- Admin: agents, categories and statistics

## Planned structure

```
src/
├── app/            Routing, providers, global layout
├── features/       One folder per feature (auth, queue, conversation, admin)
├── components/     Reusable UI components
├── services/       REST client and STOMP (WebSocket) client
├── hooks/          Custom React hooks
└── styles/
```

## Bootstrapping

```bash
npm create vite@latest . -- --template react
```
