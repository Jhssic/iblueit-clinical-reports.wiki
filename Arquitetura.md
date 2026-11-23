# Arquitetura

## Visão geral

O módulo foi construído **dentro do ecossistema I Blue It 5.0 que já existia**, e não como um sistema paralelo (ver [Decisões Técnicas](Decisoes-Tecnicas)). São três componentes próprios e dois serviços externos:

```mermaid
flowchart LR
    U[Fisioterapeuta] --> F[Front-end React<br/>iblueit-health-Infocharts]
    F -- HTTP/axios + gametoken --> B[Azure Functions<br/>Node.js · iblueit-server-side]
    B -- Mongoose --> M[(MongoDB Atlas<br/>Cluster-iblueit-v5)]
    B -- HTTP/axios + dados anonimizados --> IA[report-ai<br/>Python · FastAPI]
    IA -- SDK OpenAI --> G[Groq LLM<br/>openai/gpt-oss-20b]
    J[Exergame I Blue It<br/>Unity + PITACO] -- envia sessões --> B
```

| Componente | Tecnologia | Hospedagem |
|---|---|---|
| Front-end | React 16 + Material UI + jsPDF | Azure Container App `iblueit-frontend` (nginx) |
| Back-end | Node.js + Azure Functions + Mongoose | Azure Function App `iblueit-clinical-reports-api` |
| Serviço de IA | Python 3.12 + FastAPI + scikit-learn | Azure Container App `iblueit-report-ai` |
| Banco | MongoDB Atlas (banco `IBLUEIT`) | MongoDB Atlas |
| LLM | Groq (`openai/gpt-oss-20b`) | serviço externo |

## Fluxo de uma requisição: gerar relatório

```mermaid
sequenceDiagram
    participant T as Tela (React)
    participant S as services/api
    participant FN as GenerateClinicalReport
    participant DB as MongoDB
    participant IA as report-ai
    participant LLM as Groq
    T->>S: handleGenerate(device, period)
    S->>FN: POST /pacients/{id}/clinicalreport/generate (header gametoken)
    FN->>DB: valida token e role (RN01)
    FN->>DB: busca sessões do período e calcula as métricas
    alt dados insuficientes
        FN-->>T: success:false + campos faltantes (FA01)
    else dados suficientes
        FN->>DB: busca avaliação inicial (1º relatório do dispositivo)
        FN->>IA: POST /generate-report (dados anonimizados, até 3 tentativas)
        IA->>LLM: prompt com métricas (nome + unidade)
        LLM-->>IA: texto
        IA->>IA: checagem de coerência e de siglas
        IA-->>FN: resumo, evolução, dados brutos, coerência
        FN->>IA: POST /detect-anomaly (se houver critério de anomalia)
        FN->>DB: salva ClinicalReport + AlertRecords + log de auditoria
        FN-->>T: 201 + relatório
    end
```

## Estrutura de pastas

```
iblueit/
├── iblueit-health-Infocharts/src/        FRONT-END
│   ├── index.js / app.js                 entrada e roteador
│   ├── pages/clinicalReport/index.js     tela do relatório clínico (view)
│   ├── services/api/clinicalReport.js    chamadas HTTP com axios
│   ├── providers/                        config (BaseUrl), sessionStorage, contexto global, rotas
│   └── components/                       componentes reutilizáveis
│
├── iblueit-server-side/                  BACK-END
│   ├── GenerateClinicalReport/           cada pasta = 1 Azure Function (endpoint)
│   ├── GetClinicalReports/                 ├ function.json → rota e método HTTP
│   ├── ArchiveClinicalReport/              └ index.js      → código do endpoint
│   ├── DeleteClinicalReport/
│   ├── GetAlertCriteria/ · SaveAlertCriteria/
│   ├── shared/                           código compartilhado pelas Functions
│   │   ├── ClinicalReport.js, AlertCriteria.js, AlertRecord.js, Pacient.js…   models (Mongoose)
│   │   ├── clinicalMetrics.js            extração das métricas
│   │   ├── alertEvaluation.js            regras de alerta
│   │   ├── Validators.js                 validação de entrada
│   │   └── utils.js                      token, permissão (RN01) e formato de resposta
│   └── report-ai/                        SERVIÇO DE IA (Python)
│       ├── main.py                       API FastAPI
│       ├── narrative.py                  geração e verificação do texto
│       └── anomaly_detection.py          Isolation Forest
│
├── .github/workflows/                    CI/CD
└── start-dev.sh                          sobe tudo localmente
```

## Endpoints criados

| Método | Rota | Function | Descrição |
|---|---|---|---|
| POST | `/pacients/{pacientId}/clinicalreport/generate` | GenerateClinicalReport | gera o relatório |
| GET | `/pacients/{pacientId}/clinicalreport` | GetClinicalReports | histórico (filtros `dataIni`, `dataFim`, `archived`) |
| PATCH | `/pacients/{pacientId}/clinicalreport/{reportId}/archive` | ArchiveClinicalReport | arquiva (RN05) |
| DELETE | `/pacients/{pacientId}/clinicalreport/{reportId}` | DeleteClinicalReport | exclusão definitiva, só de relatório arquivado |
| GET / POST | critérios de alerta do paciente | GetAlertCriteria / SaveAlertCriteria | configuração de alertas (RF10) |

Serviço de IA (`report-ai`): `GET /health`, `POST /generate-report` e `POST /detect-anomaly`.

## Modelo de dados

Os relacionamentos são por **referência** (`pacientId`), como é comum no MongoDB. Os schemas estão em `iblueit-server-side/shared/`.

```mermaid
erDiagram
    PACIENT ||--o{ PLATAFORMOVERVIEW : "sessões de jogo"
    PACIENT ||--o{ CLINICALREPORT : "relatórios"
    PACIENT ||--o{ ALERTCRITERIA : "critérios"
    CLINICALREPORT ||--o{ ALERTRECORD : "alertas disparados"
    USERACCOUNT ||--o{ CLINICALREPORT : "gerou (generatedByUserId)"
```

Entidades criadas por este módulo:

- **ClinicalReport:** período, dispositivo, número de sessões, `currentMetrics`, `initialMetrics` (avaliação inicial), `resumoSessao`, `evolucao`, `dadosBrutos` (com a collection de origem de cada métrica), `coerenciaVerificada`, `avisosCoerencia`, `missingOptionalFields`, `alerts`, `archived`, `generatedByUserId`.
- **AlertCriteria:** métrica (DJ, PJ, EB), condição (deterioração consecutiva, queda percentual, abaixo do valor, anomalia por IA), valor de disparo e se está ativo.
- **AlertRecord:** cada alerta disparado, ligado ao relatório por `clinicalReportId`.

O MongoDB **não usa migrations**: o schema é definido no código (Mongoose). Campos novos não quebram documentos antigos.
