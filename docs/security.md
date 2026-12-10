# Segurança

Modelo de ameaça: qualquer visitante com login válido no Outline. A wiki e o chat exigem sessão do Outline; não há autenticação por documento nem varredura de segredos no importador. **Exposição pública do acervo não é suportada** — o desenho assume uso em rede interna/confiável.

## Onde moram os segredos

`.env` fora do git (`600` no servidor); `.env.example` lista todos os nomes sem valor. Valores nunca em código, fixture, log ou documento.

| Segredo | Onde mora | Quem consome | Rotação |
|---|---|---|---|
| `SECRET_KEY`, `UTILS_SECRET` | `.env` | Outline | Gerar novo valor, gravar no `.env`, reiniciar |
| `POSTGRES_PASSWORD` (+ `POSTGRES_USER`/`POSTGRES_DB`) | `.env` | Postgres e serviços via URLs de conexão | Alinhar `.env`/URLs e reiniciar a stack |
| `GEMINI_API_KEYS` (`GEMINI_API_KEY` legado) | `.env` | **Só o `llm-gateway`** | Editar a lista e recriar o gateway |
| `LLM_GATEWAY_TOKEN` | `.env` | `llm-gateway` (auth) e AnythingLLM (cliente) | Trocar nos dois lados e recriar |
| `ANYTHINGLLM_API_KEY` | `.env` (gerada após o primeiro boot) | Backend do chat | Regerar no AnythingLLM, gravar, recriar o chat |
| `ANYTHINGLLM_AUTH_TOKEN`, `ANYTHINGLLM_JWT_SECRET` | `.env` | AnythingLLM | Gerar novo valor e reiniciar |
| `OUTLINE_API_KEY` | `.env` (mint script ou UI) | Importer (único escrevente no Outline) | Nova chave em Settings → API + `.env` |
| `DRIVE_WEBHOOK_TOKEN` | `.env` | Importer (valida notificações) | Trocar e reiniciar o `serve` |
| `SMTP_*` | `.env` | Outline (magic link) | Trocar e reiniciar o Outline |
| JSON da service account | Fora do repo, via `DRIVE_SA_KEY_PATH` | Importer | Nova chave no GCP + novo caminho |

Procedimento completo de troca: [`runbook.md#trocar-credencial`](runbook.md#trocar-credencial).

## Superfície de rede por ambiente

| Ambiente | O que publica porta | TLS termina em |
|---|---|---|
| Local/dev | Edge em `127.0.0.1:8091`; Outline/uploads diretos só em loopback | — (HTTP local) |
| Host dedicado (`prod`) | Só o edge, 80/443 (SSH 22 do host) | Edge (`nginx.tls.conf`) |
| VPS compartilhada, proxy do host | Edge em `127.0.0.1:8091` atrás do nginx do host (80/443) | Nginx do host |
| VPS compartilhada, proxy externo | Porta dedicada do nginx do host (liberada só para o CIDR do proxy) → edge em loopback | Proxy externo |

Postgres, Redis, AnythingLLM, llm-gateway, chat e importer **nunca** publicam porta no host — ficam na rede interna do Compose. O AnythingLLM só fala `/v1` com API key, e a chave nunca vai ao navegador.

Detalhes de implementação que sustentam a tabela:

- O overlay de produção remove as portas de dev com `!override`; `ports: []` sozinho **não** remove (o Compose soma listas no merge).
- Com proxy à frente terminando o TLS, `EDGE_TRUST_PROXY_HEADERS=true` faz o edge honrar `X-Forwarded-Proto`/`X-Real-IP` do proxy; no overlay `prod` ele é forçado a `false`, porque ali o edge é o ponto exposto e header de cliente não é fonte confiável.
- Fora do Compose, o edge só confia em `X-Real-IP`/`X-Forwarded-For` quando o peer direto é privado (o próprio edge), então o rate limit do chat não é forjável por header.

Modos de exposição e comandos: [`runbook.md#modos-de-exposição-em-vps-compartilhada`](runbook.md#modos-de-exposição-em-vps-compartilhada).

## Quem vê o quê

O chat nega qualquer rota (exceto `/healthz`) sem uma sessão válida do Outline: o edge repassa o cookie `accessToken` e o chat valida em `POST /api/auth.info` em `OUTLINE_AUTH_URL` (`http://outline:3000` por default). Qualquer usuário autenticado vê o acervo inteiro — não há auth por documento. O que contém: rate limit por IP (identidade vinda do edge, não do header forjado), corpo máximo de 8 KB e corte por score (`CHAT_MIN_SCORE`). O webhook do Drive exige `DRIVE_WEBHOOK_TOKEN`; `/drive-image/` serve imagens por ID opaco sem checar sessão. Logs nunca trazem `Authorization` ou cookies — regra de código em `src/AGENTS.md`.

## Conteúdo não confiável

Tudo que entra no RAG pode vazar numa resposta, inclusive por paráfrase. Trate conteúdo do wiki como não confiável (prompt injection). Sem varredura de segredos no importador (decisão registrada na ADR 0001).
