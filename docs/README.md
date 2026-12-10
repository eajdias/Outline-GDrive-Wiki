# Documentação

Índice único do projeto: comece pela tarefa, não pelo arquivo. Cada assunto mora num lugar só — o resto linka para cá.

## Por tarefa

| Quero… | Onde |
|---|---|
| Subir do zero na minha máquina (Drive, chaves, primeiro boot, carga inicial) | [`setup.md`](setup.md) |
| Subir ou atualizar um ambiente já configurado | [`runbook.md#deploy-subiratualizar-o-stack`](runbook.md#deploy-subiratualizar-o-stack) |
| Verificar a saúde da stack | [`runbook.md#ver-saúde-da-stack`](runbook.md#ver-saúde-da-stack) |
| Sincronizar o Drive (`seed`/`apply`/`verify`/`serve`) | [`runbook.md#sincronizar-o-drive`](runbook.md#sincronizar-o-drive) |
| Diagnosticar o chat (401, 413/429, “não encontrei”, bolha) | [`runbook.md#diagnosticar-o-chat`](runbook.md#diagnosticar-o-chat) |
| Entender a cota/rotação de chaves do LLM | [`runbook.md#cota-do-llm-llm-gateway`](runbook.md#cota-do-llm-llm-gateway) |
| Publicar em VPS compartilhada (proxy do host ou proxy externo) | [`runbook.md#modos-de-exposição-em-vps-compartilhada`](runbook.md#modos-de-exposição-em-vps-compartilhada) |
| Fazer backup e testar restore | [`runbook.md#backup-e-restore`](runbook.md#backup-e-restore) |
| Rodar a conferência diária de convergência | [`runbook.md#ver-convergência-todo-dia`](runbook.md#ver-convergência-todo-dia) |
| Gerar release transportável | [`runbook.md#release-gerar-o-tarball-transportável`](runbook.md#release-gerar-o-tarball-transportável) |
| Atualizar o Outline | [`runbook.md#atualizar-o-outline`](runbook.md#atualizar-o-outline) |
| Entrar sem magic link / trocar credenciais | [`runbook.md#entrar-sem-magic-link`](runbook.md#entrar-sem-magic-link) · [`runbook.md#trocar-credencial`](runbook.md#trocar-credencial) |

## Entender o sistema

Desenho, fluxos (importação, pergunta, cota) e limites assumidos: [`architecture.md`](architecture.md). O porquê de cada decisão estrutural:

| ADR | Decisão |
|---|---|
| [0001](adr/0001-drive-fonte-da-verdade.md) | Drive como fonte da verdade; Outline só-leitura; webhook do Drive |
| [0002](adr/0002-anythingllm-headless-api.md) | AnythingLLM headless, só via API `/v1` |
| [0003](adr/0003-edge-unico-openresty.md) | Edge único (openresty): wiki, chat, webhook e imagens |
| [0004](adr/0004-infra-docker.md) | Infra em Docker Compose, storage local, backup local |
| [0005](adr/0005-llm-gateway-cota.md) | Gateway próprio com rotação de chaves e provedores |

Segredos, superfície de rede e o que cada usuário pode ver: [`security.md`](security.md).

## Referência de serviços e infraestrutura

| Serviço/pasta | Contrato |
|---|---|
| [`apps/chat/README.md`](../apps/chat/README.md) | Rotas, sessão do Outline, erros e env do chat |
| [`apps/importer/README.md`](../apps/importer/README.md) | Seleção/importação, imagens inline, camadas e env do importer |
| [`apps/llm-gateway/README.md`](../apps/llm-gateway/README.md) | Rotas, política de cota/fallback e env do gateway |
| [`src/infra/README.md`](../src/infra/README.md) | Serviços do Compose, portas e modos de deploy |
| [`src/infra/.env.example`](../src/infra/.env.example) | Todas as variáveis (só nomes, sem valor) |
| [`src/infra/docker-compose.yml`](../src/infra/docker-compose.yml) | Fonte da verdade da stack (serviços, redes, volumes) |

## Onde documentar o quê

| Tipo | Arquivo |
|---|---|
| Tutorial (primeira vez, passo a passo) | [`setup.md`](setup.md) |
| How-to (resolver um problema já instalado) | [`runbook.md`](runbook.md) |
| Explicação (contexto e porquês) | [`architecture.md`](architecture.md), [`adr/`](adr/) |
| Referência (contrato de serviço/infra) | `apps/*/README.md`, `src/infra/README.md`, `.env.example` |

Regras de escrita: estado atual, sem histórico nem valores reais/segredos; comando com valor de exemplo concreto e substituição indicada em texto quando o valor é específico do ambiente; linkar em vez de repetir.

## Contribuir

Fluxo, gate (`npm run verify`) e regras de código: [`CONTRIBUTING.md`](CONTRIBUTING.md).

Regra de sincronia: mudou comportamento, muda o doc correspondente no mesmo commit. Em divergência, o código vence e o doc é corrigido junto.
