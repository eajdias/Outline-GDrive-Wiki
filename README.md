# Outline GDrive Wiki

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![verify](https://github.com/eajdias/Outline-GDrive-Wiki/actions/workflows/verify.yml/badge.svg)](https://github.com/eajdias/Outline-GDrive-Wiki/actions/workflows/verify.yml)

Wiki com busca + chat com citações, alimentados pelo Google Drive. Escreve no Drive, lê no Outline, pergunta no chat — o importador mantém os dois destinos em sincronia.

```mermaid
flowchart LR
    Drive["Google Drive"] --> Importer["importer"]
    Importer --> Outline["Outline<br/>(leitura)"]
    Importer --> RAG["AnythingLLM<br/>(perguntas)"]
    Outline --> Edge["edge :8091"]
    RAG --> Chat["chat /chat/"]
    Chat --> Edge
```

## Para quem chega agora

| Preciso de | Onde |
|---|---|
| Subir do zero (~30 min: GCP, `.env`, `seed`, checagem) | [`docs/setup.md`](docs/setup.md) |
| Operar a stack (saúde, sync, backup, credencial) | [`docs/runbook.md`](docs/runbook.md) |
| Entender o desenho (contexto, containers, importação) | [`docs/architecture.md`](docs/architecture.md) |
| Segredos e superfície de rede | [`docs/security.md`](docs/security.md) |
| Contribuir (gate, regras, PR) | [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md) |

O porquê de cada decisão fica em [`docs/adr/`](docs/adr/). Em divergência entre doc e código, o código vence e a doc é corrigida no mesmo commit.

## Mapa do repositório

| Caminho | O que é |
|---|---|
| `apps/chat` | Chat com citações: valida a sessão do Outline, pergunta ao RAG e responde com fontes |
| `apps/importer` | Sincroniza Drive → Outline + RAG (`seed`, `apply`, `verify`, `serve` + webhook) |
| `apps/llm-gateway` | Único serviço com as chaves do provedor LLM; faz rotação por cota para o AnythingLLM |
| `packages/env`, `packages/logger`, `packages/http` | Compartilhados (`@repo/env`, `@repo/logger`, `@repo/http`) — serviço importa, nunca copia |
| `src/infra/` | Compose, edge (nginx), overlays de produção/VPS, scripts de deploy e release |
| `docs/` | Setup, runbook, arquitetura, segurança e ADRs |

Só o **edge** publica porta; Postgres, Redis, AnythingLLM, llm-gateway, chat e importer ficam na rede interna do Compose. Não há autenticação por documento: qualquer sessão válida do Outline alcança o acervo inteiro no chat (ver [`docs/security.md`](docs/security.md)).

## Rodar local

```bash
cp src/infra/.env.example src/infra/.env   # Windows: Copy-Item (ver setup.md)
docker compose -f src/infra/docker-compose.yml up -d
docker compose -f src/infra/docker-compose.yml run --rm --no-deps importer seed
# Wiki: http://127.0.0.1:8091 · Chat: http://127.0.0.1:8091/chat/
```

Pré-requisitos: Node ≥ 24, Docker Compose e credenciais de GCP Drive + Gemini para o teste fim a fim (os testes automatizados usam mock).

## Desenvolver: gate antes do PR

```bash
npm ci
npm run verify   # build de @repo/*, tsc, regras de arquitetura e testes — sem WARNING/ERROR
```

Por workspace: `npm run verify --workspace=@kb/chat` ou `--workspace=@kb/importer`.

Fluxo: branch `feat/<nome>` ou `fix/<nome>` a partir da `main`, commits em inglês no padrão conventional, doc correspondente no mesmo commit e PR com saída real dos comandos — detalhe em [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md).

## Segredos e variáveis

`.env` nunca é versionado: copie [`src/infra/.env.example`](src/infra/.env.example) (só nomes, sem valor) e preencha localmente. As chaves do provedor LLM vivem só no `llm-gateway`; a chave do AnythingLLM nunca vai ao navegador. Onde cada segredo mora: [`docs/security.md`](docs/security.md).

## Remotos: público x privado

Este repositório tem dois destinos com papéis diferentes — push é sempre explícito, sem trocar o upstream da `main`:

- **Público/genérico (`origin`, GitHub):** código utilizável por qualquer pessoa, sem segredo e sem dado de infraestrutura real.
- **Fork privado interno:** cópia de uso da equipe que pode divergir, com snapshot operacional e, no futuro, credenciais da operação. Commit privado nunca é promovido de volta ao remoto público.

```bash
git push origin main       # público/genérico
git push bitbucket main    # só no clone do fork privado (remoto bitbucket)
```

MIT — ver [`LICENSE`](LICENSE).
