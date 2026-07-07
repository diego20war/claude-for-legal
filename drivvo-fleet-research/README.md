# DRIVVO — Deep Research + Arquitetura + Prompt Executável

Entregáveis do estudo para construir uma ferramenta interna de gestão de frota
equivalente e superior ao **DRIVVO**, incluindo oportunidades de integração e melhoria.

| # | Documento | Conteúdo |
|---|---|---|
| 01 | [`01-pesquisa-drivvo.md`](./01-pesquisa-drivvo.md) | Deep research multi-fonte com verificação adversarial: funcionalidades (app pessoal + Business), plataformas, modelo de negócio, limitações e benchmark de integrações. |
| 02 | [`02-arquitetura-sistema.md`](./02-arquitetura-sistema.md) | Arquitetura completa do **FleetCore**: stack, diagrama, modelo de dados, módulos, sync offline, integrações, segurança/LGPD, roadmap e estrutura de repositório. |
| 03 | [`03-prompt-execucao.md`](./03-prompt-execucao.md) | **Master prompt** autocontido para um agente construir e executar o sistema por completo, fase a fase, com Definition of Done e checklist de aceite. |

## Resumo em 3 frases

1. O DRIVVO é um app freemium (Android/iOS/Web, 2M+ usuários) que gerencia
   abastecimento, despesas, manutenção e relatórios — mas **100% via digitação
   manual**, sem telemetria, cartão de combustível ou ERP nativos.
2. A ferramenta interna (**FleetCore**) replica todas as funções do Drivvo e
   adiciona **automação**: ingestão de telemetria/OBD/GPS, importação de cartão
   de combustível, detecção de anomalias, integração com ERP e API pública.
3. O documento 03 traz um **prompt pronto** para rodar num agente de codificação
   e gerar o sistema inteiro em 4 fases (fundações → paridade Drivvo →
   automação → integração corporativa).

## Como executar

1. Leia `01` para o contexto e `02` para a arquitetura.
2. Abra `03`, copie a seção **PROMPT MESTRE** e cole num agente de codificação.
3. Rode fase a fase, validando o Definition of Done de cada uma.

---
*Pesquisa gerada por harness de deep research (56 agentes, 22 fontes, 9 claims verificadas). Ver ressalvas metodológicas no doc 01, §7.*
