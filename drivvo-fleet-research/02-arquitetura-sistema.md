# Arquitetura Completa — Sistema de Gestão de Frota (codinome **FleetCore**)

> Ferramenta interna equivalente ao DRIVVO, com as melhorias mapeadas na pesquisa: ingestão automática (telemetria/OBD/GPS), importação de cartão de combustível, integração com ERP, API-first e detecção de anomalias. Multiplataforma (Android, iOS, Web), multi-tenant, offline-first, LGPD-ready.

---

## 1. Princípios de design

1. **API-first** — todo recurso exposto por API REST/GraphQL versionada; o app e o web consomem a mesma API. (Supera a ausência de API do Drivvo.)
2. **Offline-first no mobile** — o motorista registra sem rede; sync automático depois. (Paridade com Drivvo + confiabilidade de campo.)
3. **Ingestão automática > digitação manual** — telemetria e cartão de combustível alimentam os dados; o lançamento manual é fallback. (Principal diferencial vs. Drivvo.)
4. **Multi-tenant** — isolamento por `organization_id` em todas as tabelas (row-level security).
5. **Event-driven** — eventos de domínio (abastecimento criado, desvio detectado) fluem por fila para automações, webhooks e notificações.
6. **LGPD by design** — consentimento, minimização, trilha de auditoria, criptografia, direito ao esquecimento.
7. **Modular/monólito modular no MVP → extração de serviços quando necessário.** Não começar com microsserviços.

---

## 2. Stack tecnológica

| Camada | Escolha | Justificativa |
|---|---|---|
| **Mobile (motorista)** | **Flutter** (Dart) + Drift/SQLite | Uma base para Android/iOS, excelente offline, câmera/OCR/GPS nativos |
| **Web (gestor/admin)** | **Next.js** (React + TypeScript) | Dashboards, tabelas densas, relatórios, SSR/SEO da landing |
| **Backend/API** | **NestJS** (Node.js + TypeScript) | Modular, DI, validação, OpenAPI, ecossistema maduro |
| **Banco relacional** | **PostgreSQL 16** (+ PostGIS) | Transacional, RLS multi-tenant, geoespacial p/ rotas |
| **ORM** | **Prisma** | Type-safe, migrations, produtividade |
| **Cache/filas** | **Redis** + **BullMQ** | Cache, rate-limit, jobs assíncronos (ingestão, relatórios) |
| **Séries temporais** | **TimescaleDB** (extensão do Postgres) | Leituras de telemetria em alta frequência |
| **Object storage** | **S3** (ou MinIO on-prem) | Fotos de checklist, notas fiscais, anexos |
| **Busca/analytics** | **OpenSearch** (opcional) / Postgres materialized views | Relatórios e BI |
| **Auth** | **Keycloak** ou Auth próprio (JWT + refresh) + SSO (OIDC/SAML) | RBAC, SSO corporativo |
| **Mensageria/eventos** | **NATS** ou Redis Streams (MVP) → Kafka (escala) | Event-driven |
| **Infra** | **Docker** + **Kubernetes** (ou AWS ECS/Fargate; Railway/Render p/ MVP) | Portável |
| **IaC** | **Terraform** | Reprodutível |
| **CI/CD** | **GitHub Actions** | Build/test/deploy |
| **Observabilidade** | **OpenTelemetry** + Grafana + Loki + Prometheus | Traços, logs, métricas |
| **Notificações** | **FCM** (push) + e-mail (SES) + WhatsApp (opcional) | Lembretes/alertas |

> **Alternativa "econômica" para MVP rápido:** Supabase (Postgres+Auth+Storage+Realtime) + Next.js + Flutter. Reduz ops; migra depois se necessário.

---

## 3. Arquitetura de alto nível

```
┌──────────────────────┐     ┌──────────────────────┐
│  App Motorista        │     │  Web Gestor/Admin     │
│  (Flutter, offline)   │     │  (Next.js)            │
└──────────┬───────────┘     └──────────┬───────────┘
           │  HTTPS / REST+GraphQL (JWT) │
           └──────────────┬──────────────┘
                          ▼
              ┌───────────────────────┐
              │   API Gateway / BFF    │  (rate-limit, auth, versionamento)
              └───────────┬───────────┘
                          ▼
        ┌───────────────────────────────────────┐
        │        Backend Modular (NestJS)         │
        │  Auth · Frota · Abastecimento · Manut.  │
        │  Despesas · Checklist · Rotas · Relat.  │
        │  Integrações · Notificações · Auditoria │
        └───┬───────────────┬───────────────┬────┘
            ▼               ▼               ▼
     ┌──────────┐   ┌──────────────┐  ┌──────────────┐
     │ Postgres  │   │ Redis+BullMQ │  │ S3 / MinIO   │
     │+PostGIS   │   │ (filas/cache)│  │ (arquivos)   │
     │+Timescale │   └──────┬───────┘  └──────────────┘
     └──────────┘          ▼
                  ┌──────────────────────────┐
                  │  Workers de Integração    │
                  │  Telemetria · Cartão comb.│
                  │  ERP · OCR · Relatórios   │
                  └──────────┬───────────────┘
                             ▼
        Telemetria (Geotab/Samsara/OBD) · Cartões (WEX/Ticket Log)
        · ERP (SAP/TOTVS/Omie) · Webhooks externos
```

---

## 4. Modelo de dados (núcleo)

Todas as tabelas carregam `organization_id` (multi-tenant) + `created_at/updated_at/deleted_at` (soft delete) + trilha de auditoria.

**Identidade & tenant**
- `organizations` (id, nome, cnpj, plano, config)
- `users` (id, org_id, nome, email, papel: ADMIN|GESTOR|MOTORISTA, status)
- `roles` / `permissions` (RBAC granular)

**Frota**
- `vehicles` (id, org_id, placa, renavam, marca, modelo, ano, tipo, odometro_atual, hodometro/horimetro, tanque_l, status)
- `drivers` (id, org_id, user_id, cnh, categoria, validade_cnh)
- `vehicle_assignments` (veículo ↔ motorista, período)
- `cost_centers` (centros de custo)

**Operação (núcleo Drivvo)**
- `fuel_entries` (id, veículo, motorista, data, odometro, litros, preco_litro, valor_total, tipo_combustivel, posto, tanque_cheio?, origem: MANUAL|CARTAO|TELEMETRIA)
- `expenses` (id, veículo, categoria, valor, data, fornecedor, anexo, centro_custo)
- `maintenances` (id, veículo, tipo: PREVENTIVA|CORRETIVA, item, data, odometro, custo, oficina, status)
- `service_orders` (OS: orçamento, aprovação, itens, mão de obra, peças) *(melhoria)*
- `revenues` (id, veículo, valor, data, origem)
- `trips` (id, veículo, motorista, origem, destino, distancia, duração, geom PostGIS)
- `checklists` (template + respostas + fotos)
- `reminders` (id, veículo, tipo, gatilho: DATA|ODOMETRO, valor, status)
- `tires` (controle de pneus: posição, sulco, rodízio) *(melhoria)*
- `documents` (CRLV, seguro, licenciamento — com vencimento)

**Automação & integração (melhorias sobre o Drivvo)**
- `telemetry_readings` (Timescale: veículo, ts, odometro, velocidade, combustivel_%, lat/lon, ignição)
- `fault_codes` (DTC: veículo, código, descrição, severidade, ts)
- `fuel_card_transactions` (cartão, veículo, posto, litros, valor, ts, status_conciliação)
- `integrations` (org, tipo, credenciais cifradas, status)
- `webhooks` (org, url, eventos, secret)
- `anomalies` (veículo, tipo: CONSUMO|FRAUDE_COMB|ODOMETRO, score, evidência)

**Plataforma**
- `notifications` · `audit_log` · `attachments` · `report_jobs` · `sync_log`

---

## 5. Mapa de módulos (features)

### Paridade com DRIVVO (MVP)
1. **Cadastro de frota** — veículos, motoristas, atribuições, centros de custo.
2. **Abastecimentos** — registro manual + cálculo de consumo médio, custo/km, litros/mês, histórico de preço.
3. **Despesas** — categorização (seguro, impostos, pedágio, estacionamento, lavagem, multas…).
4. **Manutenção** — preventiva e corretiva, com histórico e custo.
5. **Receitas** — lançamento por veículo.
6. **Rotas/percursos** — quilometragem e trajetos.
7. **Checklists** — inspeções com fotos.
8. **Lembretes** — por data ou odômetro (documentos, manutenção).
9. **Perfis Gestor × Motorista** — multiusuário com permissões.
10. **Relatórios exportáveis** — PDF/Excel/CSV para compliance e auditoria.
11. **Multiplataforma + sync offline-first.**

### Melhorias sobre o DRIVVO (diferenciais)
12. **Ingestão de telemetria/OBD/GPS** — odômetro, DTC, localização automáticos (Geotab, Samsara, OBD dongle).
13. **Importação de cartão de combustível** — conciliação automática (Ticket Log, WEX, Shell Box…).
14. **Detecção de anomalias/fraude** — consumo fora do padrão, abastecimento > capacidade do tanque, odômetro retroativo, combustível sem trajeto correspondente.
15. **Ordens de serviço completas** — orçamento → aprovação → execução → custo.
16. **Integração com ERP/contabilidade** — push de custos (SAP/TOTVS/Omie/Conta Azul) via API/CSV/webhook.
17. **API pública + webhooks** — para sistemas internos.
18. **Dashboards de BI** — TCO por veículo, custo/km da frota, ranking de motoristas, projeção de manutenção.
19. **Alertas proativos multicanal** — push/e-mail/WhatsApp.
20. **Gestão documental e de pneus** — vencimentos, rodízio, vida útil.
21. **SSO corporativo (OIDC/SAML)** + RBAC granular.

---

## 6. Sync offline-first (mobile)

- Banco local **SQLite (Drift)**; escrita sempre local primeiro.
- **Outbox pattern**: mutações locais viram eventos numa fila de saída; sincronizam quando há rede.
- Resolução de conflito **last-write-wins** por campo + `updated_at`; conflitos sensíveis (financeiros) vão para revisão do gestor.
- **Idempotência**: cada mutação carrega `client_id` (UUID) para evitar duplicação.
- Delta sync por `cursor/updated_since`.

---

## 7. Integrações (workers assíncronos)

| Integração | Mecanismo | Direção |
|---|---|---|
| Telemetria (Geotab/Samsara) | Webhook + polling API; normalizador por provider | Entrada |
| OBD dongle / app GPS | MQTT/HTTP ingestão para Timescale | Entrada |
| Cartão de combustível | Import API/SFTP/CSV → conciliação com `fuel_entries` | Entrada |
| ERP/contabilidade | Push via API/webhook/relatório agendado (CSV) | Saída |
| Notificações | FCM / SES / WhatsApp Business API | Saída |
| Webhooks públicos | HMAC-assinados, retry com backoff | Saída |
| API pública | REST + GraphQL, OAuth2 client-credentials, rate-limit | Ambos |

**Padrão anti-corrupção:** cada provider tem um *adapter* que traduz seu payload para o modelo canônico interno — trocar de fornecedor não afeta o domínio.

---

## 8. Segurança, compliance e LGPD

- **AuthN**: JWT curto + refresh rotativo; SSO OIDC/SAML; MFA opcional.
- **AuthZ**: RBAC (ADMIN/GESTOR/MOTORISTA) + escopo por `organization_id` via RLS no Postgres.
- **Criptografia**: TLS em trânsito; AES-256 em repouso; credenciais de integração em cofre (Vault/KMS).
- **LGPD**: base legal e consentimento; minimização; anonimização de localização histórica; portabilidade (export) e direito ao esquecimento (soft+hard delete agendado); **DPO** e registro de tratamento.
- **Auditoria**: `audit_log` imutável (quem, o quê, quando, antes/depois).
- **Rate-limit e WAF** no gateway; secrets fora do código; SAST/DAST no CI.

---

## 9. Observabilidade & qualidade

- **OpenTelemetry** (traços distribuídos) → Grafana Tempo; métricas Prometheus; logs Loki.
- **SLOs**: disponibilidade API 99,9%; p95 de leitura < 300ms; sync < 5s pós-conexão.
- **Testes**: unit (Jest), integração (Testcontainers), e2e (Playwright web + integration_test Flutter), contrato (Pact) para integrações.
- **CI/CD**: lint → test → build → scan → deploy staging → smoke → prod (blue/green).

---

## 10. Roadmap por fases

**Fase 0 — Fundações (2–3 sem):** monorepo, auth multi-tenant, CI/CD, modelo de dados base, esqueleto Flutter + Next.js.

**Fase 1 — MVP paridade Drivvo (6–8 sem):** frota, abastecimento, despesas, manutenção, lembretes, checklist, perfis, relatórios, offline-sync. *Entregável: substituir o Drivvo internamente.*

**Fase 2 — Diferenciais de automação (6–8 sem):** ingestão de telemetria (1 provider), importação de cartão de combustível, detecção de anomalias, dashboards de BI.

**Fase 3 — Integração corporativa (4–6 sem):** ERP push, API pública + webhooks, SSO, ordens de serviço, gestão de pneus/documentos.

**Fase 4 — Escala & inteligência (contínuo):** manutenção preditiva (ML sobre DTC + histórico), otimização de rotas, multi-provider de telemetria, app white-label.

---

## 11. Estrutura de repositório (monorepo)

```
fleetcore/
├── apps/
│   ├── api/            # NestJS (backend + workers)
│   ├── web/            # Next.js (gestor/admin)
│   └── mobile/         # Flutter (motorista)
├── packages/
│   ├── shared-types/   # tipos/DTOs compartilhados (OpenAPI-gen)
│   ├── domain/         # regras de domínio puras
│   └── ui/             # design system web
├── integrations/
│   ├── telematics/     # adapters Geotab/Samsara/OBD
│   ├── fuel-cards/     # adapters WEX/Ticket Log…
│   └── erp/            # adapters SAP/TOTVS/Omie…
├── infra/
│   ├── terraform/      # IaC
│   ├── k8s/            # manifests/helm
│   └── docker/         # Dockerfiles, compose
├── docs/               # ADRs, API, runbooks
└── .github/workflows/  # CI/CD
```

---

## 12. Decisões-chave (ADR resumido)

| Decisão | Escolha | Alternativa descartada | Motivo |
|---|---|---|---|
| Arquitetura | Monólito modular | Microsserviços | Complexidade prematura no MVP |
| Mobile | Flutter | React Native | Offline + performance nativa |
| Ingestão | Event-driven + adapters | Integração ponto-a-ponto | Trocar de fornecedor sem tocar no domínio |
| Multi-tenant | RLS por org_id (schema único) | Schema/DB por tenant | Simplicidade operacional no MVP |
| Séries temporais | TimescaleDB no mesmo Postgres | Banco separado | Menos superfície operacional |
