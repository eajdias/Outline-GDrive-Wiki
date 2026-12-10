# Arquitetura

Por que este sistema existe e como as peças se ligam. Comandos ficam no [`runbook.md`](runbook.md); passo a passo de instalação no [`setup.md`](setup.md).

Três papéis bem separados: o Drive guarda a verdade, o Outline serve leitura, o AnythingLLM responde perguntas. O importer mantém os dois destinos em sincronia; o edge é o único ponto de entrada.

## Contexto

Quem usa o sistema e o que está fora dele:

![Fluxo: Google Drive → importer → Outline (leitura) e AnythingLLM (perguntas); Outline e chat /chat/ → edge :8091](assets/fluxo-arquitetura.png)

- **Leitor:** usa o wiki no navegador e pergunta no chat.
- **Editor:** cria e edita documentos no Google Docs.
- **Fora do sistema:** Google Drive (fonte da verdade) e a API do Gemini (chat + embeddings, via `llm-gateway`).

O sistema nunca escreve no Drive — só lê (`drive.readonly` + `documents.readonly`). A IA é 100% remota via API; nada de modelo local.

## Containers

Como os containers se falam (nomes iguais aos serviços em `src/infra/docker-compose.yml`):

- **edge** (`:8091`, único publicado): `/` → Outline com snippet do chat; `/chat/` → chat; `/hooks/drive` e `/drive-image/` → importer.
- **chat** → Outline (`POST /api/auth.info`, sessão pelo cookie `accessToken`), AnythingLLM (`POST /v1/workspace/.../chat`) e Redis (rate-limit).
- **AnythingLLM** → `llm-gateway` (chat + embeddings) → provedor LLM (rotação no `429`).
- **importer** → Outline (`documents.*`, com hash) e AnythingLLM (raw-text + metadata).
- **Postgres** serve Outline, chat e importer; **Redis** serve Outline e o rate-limit do chat — nenhum dos dois publica porta.

No Compose, o chat espera `outline`, `anythingllm` e `redis` ficarem healthy antes de subir.

| Peça | Papel | Detalhe |
|---|---|---|
| `apps/importer` | Espelha Drive → Outline e Drive → AnythingLLM; serve imagens | Único escrevente no Outline |
| `apps/chat` | Pergunta/resposta sobre `/v1/chat`, devolve resposta com fontes | API key só no backend; valida sessão do Outline em toda rota exceto `/healthz`; corta abaixo de `CHAT_MIN_SCORE` |
| `apps/llm-gateway` | Roteia chat e embeddings para os provedores LLM | Rotaciona chaves no 429 e troca de provedor quando todas esgotam; contrato em `apps/llm-gateway/README.md` |
| edge (openresty) | Wiki + chat + webhook + imagens num ponto | Ver [`security.md`](security.md) |
| PostgreSQL / Redis | Estado do importer + persistência do Outline; rate-limit do chat | Rede interna, sem porta publicada |

Detalhes de deploy (volumes, limites, overlays): `src/infra/README.md` e `src/infra/docker-compose.yml`.

## Importação

Como um doc novo chega aos dois destinos:

1. O `serve` detecta mudanças no Drive (`changes.watch`, com poll a cada 15 min de fallback).
2. O importer lista as mudanças incrementais (`changes.list`).
3. Cada doc novo/alterado é exportado (HTML → markdown) e hasheado.
4. Se mudou, escreve nos dois destinos, de forma independente: `documents.create/update` no Outline e raw-text + `update-embeddings` no AnythingLLM.
5. O checkpoint (`pageToken`) avança; falha num doc vai para `dead_letters` e não trava o resto.

Regras de seleção: só Google Docs; pastas em `IMPORT_DRIVE_IGNORE_FOLDERS` ficam fora; cada pasta espelha a coleção homônima (`OUTLINE_COLLECTION_MAP` por ID) ou cai na default (`OUTLINE_DEFAULT_COLLECTION_ID`). A citação enviada ao RAG aponta para `${OUTLINE_PUBLIC_URL}/doc/<outlineId>`. O hash usa o schema `2` e inclui `OUTLINE_PUBLIC_URL`: trocar o schema invalida o estado anterior, e trocar a URL pública reindexa as citações no próximo `seed`. Canal do Drive expira em até 7 dias — o `serve` renova antes (`GET /healthz` mostra o estado). Doc com falha vai para `dead_letters` sem travar o resto. Detalhes de contrato em `apps/importer/README.md`.

## Imagens inline

O export HTML traz imagem como data URI; o importador troca por `/drive-image/<docId>/<objectId>` e o `serve` resolve o `contentUri` na Docs API (cache em memória de 20 min, nada em disco). Fora do estado → 404; Docs API fora → 502.

## Pergunta

1. O navegador (bolha com `?embed=1`) envia a pergunta (`POST /ask`) com o cookie `accessToken`.
2. O chat valida a sessão em `POST /api/auth.info` do Outline (`200` ou `401`).
3. O chat aplica o rate-limit (Redis).
4. O chat consulta o workspace `kb-drive` no AnythingLLM (`/v1/chat`) — que chama o `llm-gateway` → provedor.
5. O AnythingLLM devolve `textResponse` + `sources[]` (link + score).
6. O chat responde com citações ou “não encontrei” (abaixo de `CHAT_MIN_SCORE`).

O widget nativo do AnythingLLM não devolve `sources` — por isso a UI própria é o único caminho (ver ADR 0002). Limites e erros: [`runbook.md`](runbook.md).

## Cota do LLM

O AnythingLLM não fala com o Gemini direto: aponta para o `llm-gateway`, que guarda as chaves. Cada `429` tira a chave de rotação por um cooldown e passa para a próxima; quando todas esgotam, o gateway desce para o próximo provedor de `LLM_GATEWAY_PROVIDERS`. `GET /healthz` do gateway mostra quantas chaves estão em cooldown. Contrato e env em `apps/llm-gateway/README.md`.

## Limites assumidos

- Outline não tem busca vetorial: serve leitura, não pergunta.
- Sem autenticação por documento — qualquer sessão válida do Outline alcança o acervo inteiro no chat (ver [`security.md`](security.md)).
- No **host dedicado**, produção expõe 22/80/443 com TLS terminado no edge; Postgres, Redis, AnythingLLM, llm-gateway, chat e importer nunca publicam porta. Em **host compartilhado**, 80/443 pertencem ao proxy do host ou a porta dedicada liberada só para o proxy externo, e o edge escuta só em `127.0.0.1:8091` atrás dele.

Decisões que explicam o "porquê": [`adr/`](adr/).
