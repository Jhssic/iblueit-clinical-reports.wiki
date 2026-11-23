# Pipeline de IA

O projeto usa **duas abordagens de IA** integradas a uma aplicação real:

1. **LLM** para gerar o texto clínico narrativo, com verificação automática do resultado.
2. **Isolation Forest** (aprendizado não supervisionado) para detectar sessões anômalas no histórico de cada paciente.

```mermaid
flowchart LR
    A[1. Dados<br/>collections do MongoDB] --> B[2. Pré-processamento<br/>métricas por período]
    B --> C{dados mínimos?}
    C -- não --> X[FA01: avisa o que falta<br/>IA não é acionada]
    C -- sim --> D[3. Anonimização]
    D --> E[4a. LLM<br/>texto narrativo]
    D --> F[4b. Isolation Forest<br/>anomalia]
    E --> G[5. Pós-processamento<br/>coerência · siglas · fallback]
    F --> H[alertas]
    G --> I[6. Relatório salvo e exibido]
    H --> I
```

## 1. Dados

São dados **reais** gerados pelo exergame em sessões de reabilitação, armazenados no MongoDB Atlas (`Cluster-iblueit-v5`, banco `IBLUEIT`). Não foi usado nenhum dataset pronto.

| Collection | Métricas extraídas |
|---|---|
| `plataformoverviews` | DJ (desempenho do jogador), PJ (pontos da jogada), EB (Escala de Borg) |
| `gameparameters` | CGc (carga corrente) |
| `pacients` | FR, PEmax, PImax, TEmax, TImax (capacidades por dispositivo) e contexto (condição, sexo, peso, altura) |
| `flowdatadevices` | FLi, FLe (fluxos de inspiração e expiração) |

Para testes e demonstração existe um gerador de dados sintéticos (`iblueit-server-side/seed-test-data.js`).

## 2. Pré-processamento

Arquivo: `iblueit-server-side/shared/clinicalMetrics.js`

- As sessões são filtradas pela **data real da sessão (`playFinish`)**, e não pela data de inserção no banco (`created_at`), porque o jogo envia os logs com atraso. Ver o bug descrito em [Decisões Técnicas](Decisoes-Tecnicas).
- As métricas são agregadas por período (semana, mês ou personalizado) e por dispositivo.
- Cada métrica guarda a **collection de origem** (`metricSources`), exibida no relatório em "Dados brutos", para rastreabilidade.
- **Validação de dados mínimos:** se faltar alguma métrica obrigatória (FR, PEmax, PImax, TEmax, TImax, FLi, FLe, EB), o LLM não é chamado.
- **Avaliação inicial:** o primeiro relatório do paciente, para aquele dispositivo, vira a referência fixa da seção "Evolução".
- A Escala de Borg é arredondada para inteiro em todo texto e tabela, a pedido do piloto com o professor.

## 3. Anonimização (antes de sair do servidor)

Arquivo: `GenerateClinicalReport/index.js` (bloco RNF03)

O serviço de IA e o LLM recebem só um código `PAC-XXXX` (os 4 últimos caracteres do id), condição, sexo, peso, altura e as métricas numéricas. **Nome, CPF e o id real nunca saem do back-end.** Ver [Ética e LGPD](Etica-e-LGPD).

## 4a. Modelo — LLM (texto narrativo)

Arquivo: `iblueit-server-side/report-ai/narrative.py`

- Provedor: **Groq**, modelo `openai/gpt-oss-20b`, acessado pelo SDK da OpenAI (`base_url` do Groq).
- O prompt recebe cada métrica com **sigla, nome completo e unidade** (`METRIC_LABELS`). Exemplo: `EB (Escala de Borg, 0–10): 3`.
- A resposta é pedida em JSON com as seções do relatório (resumo da sessão e evolução).
- Sem `GROQ_API_KEY` configurada, o texto é gerado por um **template determinístico** com os mesmos campos. Isso permite rodar e testar o projeto sem chave.

## 4b. Modelo — Isolation Forest (detecção de anomalia)

Arquivo: `iblueit-server-side/report-ai/anomaly_detection.py`

- **Um modelo por paciente**, treinado com o histórico de sessões dele (até 30 sessões), porque o "normal" varia muito entre pacientes conforme condição e capacidade respiratória.
- O Isolation Forest isola cada ponto com cortes aleatórios. Sessões muito diferentes do padrão são isoladas com poucos cortes e recebem uma pontuação de anomalia mais negativa.
- O parâmetro `contamination` corresponde à "sensibilidade" configurada na tela de alertas.
- Com menos de **6 sessões** (`MIN_SESSIONS`), o modelo **se recusa a classificar**, para não gerar alerta clínico sem base.
- É usado como uma das condições de alerta (`Anomalia (IA)`) em `shared/alertEvaluation.js`.

## 5. Pós-processamento e validação do resultado

| Mecanismo | O que faz | Onde |
|---|---|---|
| Checagem de coerência | Calcula a tendência real de cada métrica e compara com o que o texto afirma ("melhora", "redução"). Se houver contradição, o relatório sai com `coerenciaVerificada: false` e um aviso na tela. | `_objective_trends`, `_check_coherence` |
| Checagem de siglas | Detecta quando o modelo atribui um significado errado a uma sigla (caso real: EB descrito como "Excesso de Breathe"). | `_check_acronym_expansions` |
| Fallback | Se o Groq falhar ou responder algo que não é JSON válido, o relatório é gerado pelo template. | `_fallback_template` |
| Aviso obrigatório | Todo relatório traz o aviso de revisão pelo profissional (RN03). | `AVISO_REVISAO` |
| Tolerância a falhas | A Function tenta chamar o serviço de IA até 3 vezes (timeout de 60s). Se a anomalia falhar, o relatório continua sendo gerado e o erro fica no log. | `GenerateClinicalReport`, `alertEvaluation.js` |

## 6. Implantação

O serviço de IA roda em container (Dockerfile próprio) no **Azure Container Apps**, com deploy automático pelo GitHub Actions. Ver [Deploy e CI/CD](Deploy-e-CI-CD).

## Validação

- **Testes automatizados** da coerência, das siglas, do fallback e do Isolation Forest (ver [Testes e Qualidade](Testes-e-Qualidade)).
- **Piloto com o professor orientador**, que gerou as mudanças do PR #20: exibir as 7 variáveis principais, seção "Objetivos do Tratamento", seção "Evolução" comparando com a avaliação inicial e Borg arredondado.
- KPI previsto na RFC: avaliação de qualidade narrativa por fisioterapeutas (Likert ≥ 4,0).
