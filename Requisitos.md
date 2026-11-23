# Requisitos

Versão resumida da RFC v1.3. O documento completo, com personas, benchmark e KPIs, está no [README do repositório](https://github.com/Jhssic/iblueit-clinical-reports#readme).

## Público-alvo

- **Fisioterapeuta / equipe multidisciplinar** (usuário principal): gera, lê e exporta os relatórios e configura os alertas.
- **Paciente**: joga o I Blue It; as sessões dele alimentam os relatórios.

## Casos de uso

| # | Caso de uso |
|---|---|
| UC01 | Gerar relatório clínico |
| UC02 | Visualizar o relatório atual (com alertas em destaque) |
| UC03 | Consultar o histórico, com filtro por data |
| UC04 | Ver gráficos de evolução (DJ, CGc, FR) |
| UC05 | Exportar o relatório em PDF |
| UC06 | Configurar critérios de alerta por paciente |

## Requisitos funcionais

| # | Descrição | Onde está |
|---|---|---|
| RF01 | Aba "Relatório Clínico" para o profissional autenticado | `src/pages/clinicalReport/` |
| RF02 | Consultar automaticamente as collections do paciente | `shared/clinicalMetrics.js` |
| RF03 | Validar dados mínimos antes de acionar o LLM | `hasMinimumData` em `shared/clinicalMetrics.js` |
| RF04 | Extrair as métricas CGc, DJ e PJ (Tabela 27 de Dias, 2024) | `shared/clinicalMetrics.js` |
| RF05 | Gerar relatório narrativo em português via LLM | `GenerateClinicalReport/` + `report-ai/narrative.py` |
| RF06 | Exibir o relatório com breadcrumb e abas | `src/pages/clinicalReport/index.js` |
| RF07 | Gráficos longitudinais com filtro de período | aba "Gráficos" |
| RF08 | Exportar em PDF | `handleExportPdf` (jsPDF) |
| RF09 | Detectar critérios de deterioração e exibir alertas | `shared/alertEvaluation.js` |
| RF10 | Configurar critérios de alerta por paciente (inclui anomalia por IA) | `SaveAlertCriteria/`, `report-ai/anomaly_detection.py` |
| RF11 | Histórico completo, com filtro por data | `GetClinicalReports/` |
| RF12 | Log de auditoria de toda geração | `context.log("[AUDIT] ...")` |

## Requisitos não funcionais

| # | Descrição |
|---|---|
| RNF01 | Geração em até 30 segundos |
| RNF02 | Integração ao front e ao back existentes, sem quebrar o que já funciona |
| RNF03 | Nenhum dado de identificação direta enviado ao LLM |
| RNF04 | Seguir o padrão visual da plataforma Health InfoCharts |
| RNF05 | Código público no GitHub, licença MIT |
| RNF06 | Suportar vários terapeutas ao mesmo tempo |
| RNF07 | Reutilizar o mecanismo de autenticação já existente no `iblueit-server-side` |
| RNF08 | Em falha do LLM, exibir erro e permitir nova tentativa sem perder a seleção |

## Regras de negócio

- **RN01:** só usuários com role `Administrator` ou `Therapist` geram, consultam, arquivam ou excluem relatórios.
- **RN02:** o relatório só é gerado se houver dados mínimos das métricas obrigatórias (FR, PEmax, PImax, TEmax, TImax, FLi, FLe, EB).
- **RN03:** o texto da IA é **sugestivo**. Todo relatório exibe: *"Este relatório foi gerado automaticamente por IA e deve ser revisado pelo profissional responsável antes de ser incorporado ao prontuário clínico."*
- **RN04:** o alerta padrão dispara com 5 sessões consecutivas de queda do DJ (configurável por paciente).
- **RN05:** relatórios são **arquivados**, não apagados. A exclusão definitiva (LGPD art. 18) só é permitida sobre um relatório já arquivado.
- **RN06:** no primeiro relatório do paciente não há comparação; ele passa a ser a **avaliação inicial**, usada como referência da seção "Evolução" dos relatórios seguintes.

## Fluxos alternativos

- **FA01 — Dados insuficientes:** a IA não é acionada e a tela mostra quais campos ou collections estão vazios no período.
- **FA02 — Dados parcialmente ausentes:** o relatório é gerado com o que existe e indica as métricas opcionais que faltaram, separando "não há fonte desse dado no sistema" de "não houve dado neste período".
- **FA03 — Falha do serviço de IA:** são feitas até 3 tentativas; se todas falharem, o usuário vê a mensagem e pode tentar de novo sem reconfigurar o período.
- **FA04 — Primeiro relatório:** gerado sem comparação, como referência inicial.
- **FA05 — Alerta disparado:** é salvo um `AlertRecord` e o alerta aparece em destaque no relatório.

## Fora do escopo

Alterar as collections existentes do I Blue It, integrar com prontuários externos (HIS/EHR), gerar relatórios em tempo real durante o jogo, aplicativo mobile, prescrição clínica automatizada e idiomas além do português.
