# Prompt Executável — Construir o **FleetCore** (sistema de gestão de frota estilo DRIVVO)

> Este é o **master prompt**: cole-o num agente de codificação (Claude Code, ou equivalente) para gerar e executar o sistema por completo, fase a fase. Ele é **autocontido** — inclui contexto, requisitos, stack, modelo de dados, critérios de aceite e ordem de execução.
> Use com um agente que tenha acesso a shell, escrita de arquivos e capacidade de rodar testes.

---

## COMO USAR

1. Crie um repositório vazio `fleetcore` (ou pasta local).
2. Cole a seção **PROMPT MESTRE** abaixo como a primeira instrução do agente.
3. Rode fase por fase (o prompt pede confirmação ao fim de cada fase). Para execução autônoma total, remova a linha "Pare ao fim de cada fase e aguarde revisão".
4. Cada fase tem **Definition of Done** verificável — não avance sem ela verde.

---

## PROMPT MESTRE

```
Você é um engenheiro de software sênior encarregado de construir, do zero e por
completo, o FleetCore — um sistema interno de gestão de frota que substitui e
supera o aplicativo DRIVVO. Trabalhe de forma autônoma, mas pare ao fim de cada
fase e aguarde revisão, apresentando o Definition of Done cumprido.

## CONTEXTO DE PRODUTO
O DRIVVO é um app freemium de gestão de veículos/frota (Android, iOS, Web) que
registra abastecimentos, despesas e manutenção, calcula custo/km e consumo,
compara veículos/motoristas, envia lembretes e gera relatórios. Sua limitação:
todos os dados são DIGITADOS MANUALMENTE — não há telemetria, cartão de
combustível nem ERP nativos. O FleetCore deve ter PARIDADE com o Drivvo e
adicionar automação: ingestão de telemetria/OBD/GPS, importação de cartão de
combustível, detecção de anomalias, integração com ERP e API pública.

## REQUISITOS NÃO-FUNCIONAIS (valem para tudo)
- Multi-tenant: toda entidade tem organization_id; isolamento por Row-Level Security.
- Offline-first no mobile: escrita local primeiro, sync por outbox idempotente.
- API-first: REST + GraphQL versionados, documentados em OpenAPI.
- LGPD: consentimento, auditoria imutável, criptografia em repouso/trânsito,
  export e direito ao esquecimento.
- Papéis: ADMIN, GESTOR, MOTORISTA (RBAC granular).
- Testes automatizados em cada camada; CI que roda lint+test+build.
- Observabilidade: logs estruturados + OpenTelemetry.
- Português (pt-BR) como idioma padrão de UI, com i18n.

## STACK OBRIGATÓRIA
- Backend/API: NestJS (Node + TypeScript), Prisma, PostgreSQL 16 (+PostGIS,
  +TimescaleDB), Redis + BullMQ, S3/MinIO para arquivos.
- Web (gestor/admin): Next.js (React + TypeScript) + design system próprio.
- Mobile (motorista): Flutter (Dart) + Drift/SQLite offline.
- Auth: JWT + refresh rotativo, OIDC/SAML SSO, MFA opcional.
- Infra: Docker + docker-compose (dev) e manifests K8s + Terraform (prod).
- CI/CD: GitHub Actions.
- Monorepo com a estrutura apps/ packages/ integrations/ infra/ docs/.

## MODELO DE DADOS (núcleo — expanda conforme necessário)
organizations, users, roles, permissions, vehicles, drivers,
vehicle_assignments, cost_centers, fuel_entries (origem MANUAL|CARTAO|TELEMETRIA),
expenses, maintenances (PREVENTIVA|CORRETIVA), service_orders, revenues, trips
(PostGIS), checklists, reminders (gatilho DATA|ODOMETRO), tires, documents,
telemetry_readings (Timescale), fault_codes (DTC), fuel_card_transactions,
integrations, webhooks, anomalies, notifications, audit_log, attachments,
report_jobs, sync_log. Todas com created_at/updated_at/deleted_at.

## ENTREGA POR FASES (execute em ordem)

### FASE 0 — Fundações
- Monorepo com apps/api, apps/web, apps/mobile, packages/shared-types,
  integrations/, infra/, docs/.
- docker-compose com Postgres+PostGIS+Timescale, Redis, MinIO.
- NestJS bootando com healthcheck; Prisma com schema base + migrations;
  Auth multi-tenant (registro de org, login, JWT, RBAC, RLS).
- Next.js e Flutter com tela de login consumindo a API.
- GitHub Actions rodando lint+test+build.
- ADR-0001 registrando as decisões de stack.
DoD: `docker-compose up` sobe tudo; `POST /auth/register` cria org+admin;
login retorna JWT; CI verde; healthcheck 200.

### FASE 1 — MVP paridade DRIVVO
Implemente (API + web + mobile) os módulos:
- Frota: CRUD de vehicles, drivers, assignments, cost_centers.
- Abastecimentos: registro; cálculo automático de consumo médio (km/l),
  custo/km, litros/mês, histórico de preço.
- Despesas: CRUD com categorias (seguro, impostos, pedágio, estacionamento,
  lavagem, multas, licenciamento).
- Manutenção: preventiva e corretiva, histórico e custo.
- Receitas: CRUD por veículo.
- Rotas: registro de trip com distância.
- Checklists: template + resposta com foto (upload S3).
- Lembretes: por data ou odômetro, com notificação.
- Perfis Gestor × Motorista com permissões.
- Relatórios: consumo, custo/km, TCO por veículo — export PDF/Excel/CSV.
- Mobile offline-first com outbox + sync idempotente + resolução de conflito.
DoD: um motorista registra abastecimento OFFLINE no app, reconecta, e o dado
aparece no web do gestor; relatório de custo/km exporta corretamente; testes
e2e cobrindo o fluxo passam.

### FASE 2 — Diferenciais de automação
- Ingestão de telemetria: adapter para 1 provider (ex.: Geotab OU simulador OBD)
  gravando telemetry_readings (Timescale) e fault_codes (DTC); atualização
  automática do odômetro do veículo.
- Importação de cartão de combustível: importador CSV/API → fuel_card_transactions
  → conciliação automática com fuel_entries.
- Detecção de anomalias: jobs que sinalizam consumo fora do padrão,
  abastecimento > capacidade do tanque, odômetro retroativo, combustível sem
  trajeto correspondente → tabela anomalies + alerta.
- Dashboards de BI no web: custo/km da frota, ranking de motoristas, projeção
  de manutenção.
DoD: importar um CSV de cartão concilia transações automaticamente; injetar
telemetria atualiza odômetro sem digitação; uma anomalia plantada é detectada
e alertada.

### FASE 3 — Integração corporativa
- Push para ERP: adapter que exporta custos/OS via API/webhook/CSV agendado.
- API pública: REST+GraphQL com OAuth2 client-credentials, rate-limit, docs
  OpenAPI publicadas; webhooks HMAC-assinados com retry.
- SSO OIDC/SAML; ordens de serviço (orçamento→aprovação→execução→custo);
  gestão de pneus e documentos com vencimento.
DoD: um app externo autentica via client-credentials e lê veículos; um evento
de custo dispara webhook assinado; uma OS percorre todo o fluxo de aprovação.

### FASE 4 — Escala & inteligência (planejar, não obrigatório no MVP)
- Manutenção preditiva (ML sobre DTC+histórico), otimização de rotas,
  multi-provider de telemetria, white-label.

## REGRAS DE EXECUÇÃO
- Antes de codar cada fase, escreva um plano curto e os testes (TDD quando viável).
- Commits pequenos e descritivos; um branch por fase; PR ao fim da fase.
- Nunca deixe segredos no código; use .env + cofre.
- Ao fim de cada fase, rode todos os testes, mostre o DoD cumprido e PARE para revisão.
- Se algo estiver ambíguo, assuma o default mais simples e documente num ADR.
- Documente a API (OpenAPI) e mantenha um README rodável (`make dev`).

Comece pela FASE 0. Apresente primeiro o plano da Fase 0 e a estrutura de
diretórios que vai criar, depois execute.
```

---

## APÊNDICE A — Prompts de fase isolados (para rodar uma fase por vez)

Se preferir controlar manualmente, use estes gatilhos curtos após o Prompt Mestre:

- **`Execute a FASE 0.`** — fundações + auth + CI.
- **`Execute a FASE 1.`** — MVP paridade Drivvo.
- **`Execute a FASE 2.`** — telemetria + cartão + anomalias + BI.
- **`Execute a FASE 3.`** — ERP + API pública + SSO + OS.
- **`Gere o plano da FASE 4.`** — roadmap de ML/escala.

## APÊNDICE B — Checklist de aceite do MVP (paridade + diferencial)

Paridade DRIVVO:
- [ ] Registrar abastecimento e ver consumo médio, custo/km, litros/mês, histórico de preço
- [ ] Categorizar despesas (seguro, impostos, pedágio, estacionamento, lavagem…)
- [ ] Manutenção preventiva e corretiva com histórico
- [ ] Receitas por veículo
- [ ] Rotas/percursos com quilometragem
- [ ] Checklist com foto
- [ ] Lembretes por data e por odômetro
- [ ] Perfis Gestor × Motorista
- [ ] Relatórios exportáveis (PDF/Excel/CSV)
- [ ] App multiplataforma com sync offline

Diferenciais sobre o DRIVVO:
- [ ] Telemetria/OBD atualiza odômetro automaticamente
- [ ] Cartão de combustível concilia transações automaticamente
- [ ] Detecção de anomalia/fraude de combustível
- [ ] Integração de custos com ERP
- [ ] API pública + webhooks
- [ ] Dashboards de BI (TCO, ranking, projeção)
- [ ] SSO corporativo + RBAC granular
- [ ] Conformidade LGPD (auditoria, export, esquecimento)

## APÊNDICE C — Riscos e mitigações

| Risco | Mitigação |
|---|---|
| Escopo grande demais | Congelar MVP na Fase 1; diferenciais só depois de paridade validada |
| Integrações de telemetria variam por fornecedor | Padrão adapter + anti-corrupção; começar com 1 provider/simulador |
| Cartões de combustível BR ≠ US | Mapear fornecedores nacionais (Ticket Log, Shell Box, Goodcard) na Fase 2 |
| Sync offline com conflito | Outbox idempotente + LWW por campo + revisão de conflitos financeiros |
| LGPD | Design by default; DPO; auditoria imutável desde a Fase 0 |
| Preços do Drivvo não confirmados | Levantar antes de qualquer comparação comercial (ver pesquisa, §2) |
