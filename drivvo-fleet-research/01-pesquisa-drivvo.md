# Deep Research — DRIVVO (Gestão de Frota)

> Relatório de pesquisa multi-fonte com verificação adversarial (56 agentes, 22 fontes coletadas, 9 claims verificadas → 9 confirmadas, 0 refutadas). Data: 2026-07-07.
> Metodologia: fan-out de buscas em 5 ângulos → coleta de fontes → extração de claims falsificáveis → verificação por 3 votos (necessário 2/3 para refutar) → síntese com citações.

---

## 1. Sumário executivo

O **DRIVVO** é um aplicativo **freemium** de gestão de veículos e frotas, disponível de graça em **três plataformas — Android, iOS e Web** — com dados sincronizados na mesma conta. É usado por **mais de 2 milhões de pessoas** (número autodeclarado; ~5,2M downloads Android no AppBrain tornam a cifra plausível).

- **App pessoal (grátis + tier Pro opcional):** registra abastecimentos, despesas e manutenção; calcula **custo por km, litros por mês e histórico de preços**; categoriza despesas (seguro, impostos, estacionamento, pedágios, lavagem).
- **Drivvo Empresas/Business (planos pagos, trial de 15 dias sem cartão):** centraliza a operação — monitora abastecimentos em "tempo real", compara consumo entre veículos e motoristas, **detecta desvios**, envia **lembretes automáticos de manutenção** e gera **relatórios exportáveis** para compliance e auditoria.

**Limitação central (e maior oportunidade):** o "tempo real" do Drivvo é **lançamento manual** feito pelo motorista no app — **não há telemetria/OBD/GPS nativos**, nem importação automática de cartão de combustível, nem integração nativa com ERP. Toda a inteligência depende de o motorista digitar os dados. É exatamente aí que uma ferramenta interna pode superá-lo.

**Benchmark de mercado (para o que construir a mais):** o **Fleetio** é a referência de integrações — ingestão automática de odômetro/DTC/localização via telemetria, importação automática de transações de cartão de combustível, e push de custos para ERP via CSV/relatórios agendados/webhooks/API.

---

## 2. Plataformas e modelo de negócio

| Aspecto | Detalhe | Confiança |
|---|---|---|
| Plataformas | Android, iOS, Web (mesma conta, dados sincronizados) | Alta |
| Modelo | Freemium: pessoal grátis + **Drivvo Pro** (pessoal pago) + planos de Frota | Alta |
| Trial frota | 15 dias, sem cartão de crédito | Alta |
| Base de usuários | "Mais de 2 milhões" (autodeclarado) | Média |
| Downloads | ~5,2M no Android (AppBrain) | Média |
| Idiomas | Multi-idioma (PT-BR, EN, ES etc.) | Alta |

> ⚠️ **Lacuna:** os **valores específicos** dos planos de Frota (preço por veículo/mês, tiers, limites) **não foram confirmados** por fonte verificável — a página `/pricing/` existe mas os números não sobreviveram à verificação. Deve ser levantado diretamente antes de qualquer decisão comercial de comparação.

---

## 3. Funcionalidades — App pessoal

Confirmado (alta confiança):

- **Abastecimentos:** registro de cada abastecimento; cálculo automático de **consumo médio (km/l)**, **custo por km**, **litros por mês** e **histórico de preços** do combustível.
- **Despesas:** categorização por tipo — seguro, impostos, estacionamento, pedágios, lavagem, multas, licenciamento, taxas e mais.
- **Manutenção:** registro de serviços realizados e planejados.
- **Receitas:** lançamento de ganhos (útil para motoristas de app).
- **Relatórios:** consumo médio, gasto mensal, custo por km, evolução no tempo.
- **Multiplataforma + sync:** entrada por celular, consulta e relatórios na web.

## 4. Funcionalidades — Drivvo Empresas/Business

Módulos identificados nas páginas oficiais de frota (PT-BR/EN):

- **Abastecimentos** — monitoramento em "tempo real" (via lançamento), comparação de consumo entre veículos e motoristas, **detecção de desvios/anomalias**.
- **Despesas** — controle centralizado de custos por veículo/centro de custo.
- **Manutenções** — preventiva e corretiva, com **lembretes automáticos** por km ou data.
- **Receitas** — controle de faturamento por veículo.
- **Percursos/Rotas** — registro de trajetos e quilometragem.
- **Checklists** — inspeções operacionais do veículo.
- **Lembretes** — vencimentos (documentos, manutenção, licenciamento).
- **Perfis de colaborador** — papéis de **Gestor** e **Motorista** (multiusuário com permissões).
- **Relatórios exportáveis** — para decisão, compliance e auditoria.

> ⚠️ **Lacuna:** o conjunto completo de features exclusivas do Business (controle de pneus, cotações, gestão documental avançada, permissões granulares, eventuais integrações nativas) não foi mapeado exaustivamente — a estrutura acima é o núcleo confirmado + módulos vistos nos snippets oficiais.

---

## 5. Limitações do DRIVVO (oportunidades de melhoria)

| # | Limitação do Drivvo | Oportunidade na ferramenta interna |
|---|---|---|
| 1 | **Dados 100% manuais** (motorista digita abastecimento/km) | **Ingestão automática** via telemetria/OBD/GPS (odômetro, DTC, localização) |
| 2 | Sem importação de **cartão de combustível** | **Auto-importação** de transações (conciliação automática) |
| 3 | Sem integração nativa com **ERP/contabilidade** | **Push de custos** para ERP via API/CSV/webhooks |
| 4 | Sem **API pública** robusta documentada | **API-first** + webhooks para integração com sistemas internos |
| 5 | Detecção de desvio depende de dados digitados | **Detecção de fraude/anomalia** com dados reais (telemetria × combustível) |
| 6 | Relatórios prontos, pouca **BI/customização** | **Dashboards analíticos** + exportação para BI |
| 7 | Reclamações de login/troca de plano (Reclame Aqui) | **UX de onboarding e billing** mais robusta; SSO corporativo |
| 8 | Foco em registro, não em **workflow de oficina** | **Ordens de serviço** completas, aprovações, orçamentos |

---

## 6. Benchmark de integrações (referência: Fleetio)

O que uma ferramenta "Drivvo-plus" deveria integrar, com base no líder de integrações:

- **Telemetria/GPS (alta confiança):** sincroniza odômetro, importa alertas de falha **DTC (Diagnostic Trouble Codes)** e mostra localização atual. Parceiros: Geotab, Samsara, Ford Pro, Caterpillar VisionLink, John Deere Operations Center, Verizon Connect, Webfleet, Teletrac Navman, Zubie; cobertura internacional via Fleet Complete, KeepTruckin/Motive, Telemax.
- **Cartão de combustível (alta confiança):** auto-importação de transações após mapear cartões → veículos. Redes: WEX, FLEETCOR/Fuelman, Comdata, EFS; via API: AtoB, CarIQ, Coast, Intevacon. *(Cobertura US/Canadá — no Brasil os equivalentes seriam Ticket Log, Shell Box/Sem Parar, Goodcard, Link, Abastece Aí, etc.)*
- **ERP/contabilidade (média confiança):** push de custos, POs, ordens de serviço e uso de peças via CSV, relatórios agendados, webhooks e API. Destinos: QuickBooks Online, Sage, Xero, NetSuite, SAP. *(No Brasil: TOTVS, SAP, Omie, Conta Azul, Sankhya.)*

---

## 7. Ressalvas metodológicas

1. `drivvo.com/en-US/` retornou **HTTP 403** a fetch direto; a verificação do Drivvo dependeu do índice de busca reproduzindo a cópia do próprio site + subpáginas paralelas — sólido, mas não é fetch do canônico.
2. Claims de features vêm de **sites dos próprios fornecedores** (Drivvo primário, Fleetio secundário) — são claims de *disponibilidade/marketing*, não métricas auditadas.
3. "2 milhões de usuários" é **autodeclarado**, sem data nem divisão pessoal/frota.
4. Dados da Fleetio têm defasagem (KeepTruckin→Motive em 2022) e restrições regionais.
5. Fleetio é **concorrente/benchmark**, não o Drivvo — usado para mapear oportunidades, não para descrever o que o Drivvo já faz.

## 8. Perguntas em aberto (a levantar antes do build)

- Preços e limites exatos dos planos de Frota do Drivvo.
- Conjunto completo de features do Business (pneus, cotações, permissões granulares).
- O Drivvo oferece **alguma** API pública / integração nativa? (Evidência sugere que não.)
- Requisitos regulatórios BR: LGPD, notas fiscais de combustível, integração com fornecedores nacionais de cartão/telemetria.

## 9. Fontes principais

- https://www.drivvo.com/en-US/ *(primária, 5 claims)*
- https://www.drivvo.com/en/personal-use/
- https://www.drivvo.com/en/fleet-management/ · https://www.drivvo.com/pt-BR/fleet-management/
- https://www.drivvo.com/pricing/
- https://www.fleetio.com/solutions/integrations *(secundária, benchmark, 4 claims)*
- https://help.fleetio.com · https://www.fleetio.com/features/developer-api
- AppBrain / Similarweb (dados de download) · Reclame Aqui (críticas de usuários BR)
