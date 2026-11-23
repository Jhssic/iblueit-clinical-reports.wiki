# I Blue It — Relatório Clínico com IA

Módulo de **geração automatizada de relatórios clínicos narrativos** para o **I Blue It**, um exergame de reabilitação respiratória desenvolvido na UDESC (Grimes et al., 2018; atualmente na versão 5.0). O paciente joga usando a respiração por meio do dispositivo PITACO, e cada sessão é registrada no MongoDB Atlas. Este módulo transforma esses dados em um relatório clínico em português que o fisioterapeuta revisa e incorpora ao prontuário.

> Projeto da disciplina de Portfólio — Engenharia de Software, Católica SC · Linha **IA**
> Autora: Jhessica Maria Alves Fernandes · Orientador: Prof. Claudinei Dias

## O problema

Os dados das sessões ficavam armazenados nas collections do MongoDB sem nenhum tratamento clínico. O fisioterapeuta precisava consultar os números manualmente e redigir o relatório de evolução, gastando cerca de **30 a 45 minutos por semana**, sem padronização entre profissionais e com a maior parte dos dados nunca chegando à documentação clínica.

## O que o sistema faz

1. O profissional escolhe **paciente, período e dispositivo** (Pitaco, Manovacuômetro ou Cinta) e clica em gerar.
2. O back-end busca as sessões do período no MongoDB e calcula as métricas clínicas (DJ, PJ, CGc, FR, PEmax, PImax, Escala de Borg…).
3. Se não houver dados mínimos, o sistema **não aciona a IA** e informa o que está faltando.
4. Os dados são **anonimizados** e enviados a um serviço de IA que escreve o relatório narrativo usando um LLM (Groq).
5. O texto gerado é **conferido contra os números reais**: se o modelo afirmar uma melhora que os dados não mostram, o relatório é sinalizado.
6. Os **critérios de alerta** do paciente são avaliados, incluindo **detecção de anomalia com Isolation Forest**.
7. O relatório é salvo, aparece na tela com a evolução em relação à **avaliação inicial** e pode ser exportado em PDF.

## Links

| | |
|---|---|
| Aplicação em produção | `<URL do front em produção>` |
| API (Azure Functions) | https://iblueit-clinical-reports-api-endwfqcrd0gbbghb.mexicocentral-01.azurewebsites.net/api |
| RFC completa (v1.3) | [README do repositório](https://github.com/Jhssic/iblueit-clinical-reports#readme) |
| Pôster | `<link do pôster>` |

## Navegação

- [Requisitos](Requisitos): requisitos funcionais, não funcionais e regras de negócio
- [Arquitetura](Arquitetura): componentes, estrutura de pastas e fluxo de uma requisição
- [Pipeline de IA](Pipeline-de-IA): dados → pré-processamento → modelos → pós-processamento
- [Ética e LGPD](Etica-e-LGPD): privacidade, anonimização e responsabilidade clínica
- [Decisões Técnicas](Decisoes-Tecnicas): registro das escolhas e mudanças de rota
- [Como Rodar Localmente](Como-Rodar-Localmente)
- [Deploy e CI/CD](Deploy-e-CI-CD)
- [Testes e Qualidade](Testes-e-Qualidade)
- [Limitações e Próximos Passos](Limitacoes-e-Proximos-Passos)
