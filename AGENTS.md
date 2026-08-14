# AGENTS.md — PFT Admin

> Contexto para agentes de IA trabalhando neste repositório (back-office de moderação em Vue).

## Bounded context

**Moderação da plataforma**: gestão de usuários (ban/suspensão), moderação de chat, monitoramento de streams e tratamento de denúncias. **Não** é backend e **não** é o cliente viewer nem o dashboard do streamer — o viewer usa `PFTWeb` (React) e o streamer usa `PFTDashboard` (Angular). Toda a lógica de negócio vive nos microserviços; aqui há apenas apresentação e integração via APIs.

## Stack e estrutura

- Vue 3 (Composition API) + TypeScript + Vite.
- Estado com Pinia.
- HTTP para `/api` e WebSocket (`@pft/ws-client`) para `/ws`, ambos via Nginx ingress.
- Contratos via `@pft/contracts` (versão exata — nunca `latest`).

```
src/
  features/
    users/         # UserManagement: ban/suspensão
    chat/          # ChatModeration: remoção de mensagens, mute
    streams/       # StreamMonitor: status das streams
    reports/       # Reports: denúncias
  core/
    api/           # ApiClient HTTP (JWT de admin)
    ws/            # WsClient (@pft/ws-client)
    auth/          # login/JWT, guards de papéis
  environments/
```

## Decisões que afetam este serviço (ADRs)

- ADR 0001: Registrar decisões de arquitetura (obrigatório seguir o formato).
- ADR 0010: o **PFTChat termina a conexão WebSocket**; o Gateway tunela WSS e valida JWT. O frontend usa o `@pft/ws-client` para se conectar (handshake autenticado, join/leave, mensagens) — não implementa protocolo WS próprio.
- ADR 0015: o cliente WS vem do pacote **`@pft/ws-client`** (repositório PFTWsClient), consumido como dependência — não é lib interna deste repo.
- ADR 0017: o front-end é dividido em três aplicações (React/Angular/Vue); este repo é o **back-office de moderação em Vue 3**; o cliente viewer é o `PFTWeb` (React) e o dashboard do streamer é o `PFTDashboard` (Angular).

## Contratos usados (@pft/contracts)

- Versão exata no `package.json` (`"@pft/contracts": "x.y.z"` — nunca `latest`).
- DTOs/tipos consumidos: respostas de auth, payloads de chat, estados de live (`StreamStatus`), usuários e denúncias.

## Dependências de repositório

| Pacote | Repo | Papel |
|---|---|---|
| `@pft/contracts` | `PFTContracts` | DTOs, eventos, enums |
| `@pft/ws-client` | `PFTWsClient` | cliente WebSocket |

## Comandos

```bash
npm run lint
npm run test
npm run build
```

## Referências

- Diagramas C4/UML em `PFTDocs/architecture/` (ver índice em `PFTDocs/context/README.md`).
- Regras de release: `PFTDocs/templates/service/blueprint.md`.
