# src/infra — stack Docker

Compose do Outline + Postgres + Redis, AnythingLLM headless, chat UI, edge openresty e importador Drive. Comandos de operação em [`docs/runbook.md`](../../docs/runbook.md).

```bash
docker compose -f src/infra/docker-compose.yml up -d
docker compose -f src/infra/docker-compose.yml ps
docker compose -f src/infra/docker-compose.yml logs -f outline
```

| Serviço | Porta | Papel |
|---|---|---|
| `outline` | 127.0.0.1:`OUTLINE_DIRECT_PORT` (3000, acesso direto) | wiki de leitura |
| `postgres` / `redis` | internas | persistência do Outline |
| `llm-gateway` | interna (8090) | rota chat/embeddings entre o AnythingLLM e os provedores; roda chaves e provedores no 429 |
| `anythingllm` | interna | RAG headless, só `/api/v1` (`kb-drive`) |
| `chat` | interna | pergunta/resposta com citações |
| `importer` | interna (8787) | `serve` + one-shot `seed`/`apply`/`verify` |
| `edge` | `$EDGE_BIND_IP`:8091 (default 127.0.0.1) | wiki + `/chat/` + `/hooks/drive` + `/drive-image/` |
| `uploads` | 127.0.0.1:`UPLOADS_DIRECT_PORT` (8080) | nginx legado de anexos antigos |

Modos: local (`up -d`, portas de acesso direto em loopback) · host dedicado (`-f docker-compose.prod.yml`: só o edge publica 80/443 com TLS) · host compartilhado (`-f docker-compose.vps.yml` ou `DEPLOY_ENV=vps`: sem portas diretas, edge em `EDGE_BIND_IP` sem TLS atrás de proxy — do host em 80/443 (`host-nginx/wiki.conf.example`) ou externo numa porta dedicada liberada só para o CIDR dele (`host-nginx/wiki-proxy.conf.example`); passo a passo em [`docs/runbook.md`](../../docs/runbook.md#modos-de-exposição-em-vps-compartilhada)). Os overlays removem as portas com `!override`; `ports: []` sozinho não remove.

`.env` a partir de `.env.example` (nunca versionado). Conteúdo vem do Drive; `outlinedata` guarda só anexos/avatares.
