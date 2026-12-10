# chat — pergunta/resposta com citações

Backend Node/TS sem framework sobre `/v1/workspace/<slug>/chat` do AnythingLLM. Devolve `answer` + `sources[]` (link + score) e `notFound` abaixo do corte. A API key fica só no backend — nunca no navegador.

## Contrato

| Rota | Exige sessão | Descrição |
|---|---|---|
| `GET /healthz` | não | `200 {"status":"ok"}` |
| `GET /`, `/app.js`, `/styles.css`, `/render.js`, `/widget.js`, `/embed-demo.html` | sim | UI do chat e snippet da bolha (o edge injeta `widget.js` no wiki; `CHAT_ALLOW_EMBED=1` libera o iframe `?embed=1`) |
| `POST /ask` | sim | Body `{ "question": "..." }` → `{ answer, notFound, sources[] }` |

Toda rota exceto `/healthz` exige sessão válida do Outline: o cookie `accessToken` é validado em `POST ${OUTLINE_AUTH_URL}/api/auth.info` (default `http://outline:3000`). Erros de `/ask`: `401` sem sessão, `400` pergunta inválida, `405` método diferente de POST, `413` corpo grande, `429` rate limit, `502`/`503`/`504` falha do AnythingLLM.

## Rodar e testar

O caminho suportado é a stack completa ([`docs/setup.md`](../../docs/setup.md)): o chat depende de Outline (sessão), AnythingLLM (resposta) e Redis (rate-limit, com fallback em memória).

```bash
npm run verify --workspace=@kb/chat   # tsc + check-rules + node --test (sem Gemini real)
```

Para desenvolver isolado, aponte as URLs para instâncias acessíveis do host (exporte a chave na shell a partir do seu `.env` — nunca cole o valor em comando nem documento) e rode:

```bash
ANYTHINGLLM_API_URL=http://localhost:3001 \
ANYTHINGLLM_API_KEY="$ANYTHINGLLM_API_KEY" \
ANYTHINGLLM_WORKSPACES=kb-drive \
OUTLINE_AUTH_URL=http://127.0.0.1:3000 \
npm start --workspace=@kb/chat
```

## Env e limites

Nomes e defaults em `src/infra/.env.example` (`CHAT_*`, `ANYTHINGLLM_*`, `OUTLINE_AUTH_URL`). Limites operacionais e diagnóstico (401/413/429, cota): [`docs/runbook.md#diagnosticar-o-chat`](../../docs/runbook.md#diagnosticar-o-chat).
