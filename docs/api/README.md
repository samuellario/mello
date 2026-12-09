# API contracts

The REST API is documented automatically with **springdoc-openapi**: once running, open `/swagger-ui.html`.

## REST (summary)

| Method and path | Access | Description |
|---|---|---|
| `POST /api/auth/login` | Public | Returns a JWT |
| `POST /api/widget/conversations` | Widget | Starts a conversation, returns a visitor token |
| `GET /api/conversations` | Agent | Lists conversations (filters, pagination) |
| `GET /api/conversations/{id}` | Agent | Conversation with messages |
| `POST /api/conversations/{id}/assign` | Agent | Assigns the conversation to the current agent |
| `PATCH /api/conversations/{id}` | Agent | Changes status or corrects urgency/category |
| `POST /api/conversations/{id}/suggestion` | Agent | Regenerates the AI suggestion |
| `GET/POST/PUT/DELETE /api/admin/categories` | Admin | Categories CRUD |
| `GET/POST/PUT/DELETE /api/admin/users` | Admin | Agents CRUD |
| `GET /api/admin/stats` | Admin | Statistics |

## WebSocket (STOMP)

| Destination | Direction | Purpose |
|---|---|---|
| `/ws` | Connect | Handshake. Agents authenticate with JWT, widget with visitor token |
| `/app/widget.send` | Customer → server | Customer sends a message |
| `/app/agent.reply` | Agent → server | Agent sends a reply |
| `/topic/queue` | Server → agents | New conversations/messages and AI updates |
| `/topic/conversation.{id}` | Server → both | Messages of one conversation |
