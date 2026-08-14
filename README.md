# PFT Admin — PFT Frontend (moderação, Vue)

> Back-office de **moderação**: usuários, chat, streams e denúncias.

## Visão geral

Aplicação **Vue 3 + Pinia + TypeScript** para a equipe de moderação da plataforma. Usa **`@pft/ws-client`** para canais de moderação/presença e **`@pft/contracts`** para DTOs/tipos.

Fluxos:

- Gestão de usuários (ban/suspensão).
- Moderação de chat (remoção de mensagens e mute).
- Monitoramento de streams.
- Tratamento de denúncias.

## Stack

- Vue 3 (Composition API) + TypeScript + Vite
- Estado: Pinia
- Comunicação: HTTP (`/api`) + WebSocket (`/ws`) via Nginx ingress
- Pacotes: `@pft/ws-client`, `@pft/contracts` (versões exatas)

## Requisitos

- Node 20+

## Rodando local

```bash
npm install
npm run dev
```

## Testes

```bash
npm run test
npm run lint
npm run build
```

## CI/CD

- CI: lint + testes + build → GHCR
- CD: deploy automático no tag `v*` (docker compose no VPS)

## Documentação

- Diagramas: [`level-2-containers.puml`](https://github.com/TiagoRCunha/PFTDocs/blob/main/architecture/c4/level-2-containers.puml), [`c4/level-3/admin.puml`](https://github.com/TiagoRCunha/PFTDocs/blob/main/architecture/c4/level-3/admin.puml)
- Contexto para agentes de IA (ADRs aplicáveis): veja o `AGENTS.md` na raiz deste repositório.
