# convohub-wire

Real-time WebSocket layer for ConvoHub, powered by [Centrifugo v5](https://centrifugal.dev).

## Setup

```bash
cp .env.example .env
# Fill in your secrets in .env
docker compose up -d
```

Admin UI: http://localhost:8000/admin

## Namespaces

| Namespace      | Purpose                                 |
|----------------|-----------------------------------------|
| `conversation` | Per-conversation channels, with history |
| `user`         | User-level presence/notifications       |

## Channel naming

- Conversation: `conversation:<conversation_id>`
- User inbox: `user:<external_user_id>`

## Production

```bash
docker compose -f docker-compose.prod.yml up -d
```
