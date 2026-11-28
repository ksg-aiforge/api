# AI Forge — API contract

Proto-контракт сервиса `TenderAPI` проекта AI Forge (хакатон «ИИкузница»): список, карточка и счётчик закупок, комментарии. HTTP-маршруты (`/api/v1/...`) описаны аннотациями grpc-gateway.

Используется в [backend](https://github.com/ksg-aiforge/backend) и [frontend](https://github.com/ksg-aiforge/frontend).

```bash
buf lint
buf breaking --against '.git#branch=main'
```
