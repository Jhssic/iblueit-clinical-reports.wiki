# Como Rodar Localmente

## Pré-requisitos

- Node.js e npm
- Azure Functions Core Tools (`func`)
- Python 3.12+
- Acesso a um MongoDB (Atlas ou local)
- Opcional: uma chave do Groq (`GROQ_API_KEY`). Sem ela, o relatório é gerado por template.

> O back-end usa `mongoose 5.9.2`, herdado do sistema original. O guia detalhado de ambiente, com os problemas conhecidos em Ubuntu recente (libssl1.1, IPv6, variáveis do .NET), está em [`SETUP_LOCAL.md`](https://github.com/Jhssic/iblueit-clinical-reports/blob/main/SETUP_LOCAL.md).

## 1. Clonar

```bash
git clone https://github.com/Jhssic/iblueit-clinical-reports.git
cd iblueit-clinical-reports
```

## 2. Back-end (Azure Functions)

```bash
cd iblueit-server-side
npm install
cp local.settings.template.json local.settings.json
```

Edite o `local.settings.json` (ele está no `.gitignore` e não vai para o repositório):

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "",
    "FUNCTIONS_WORKER_RUNTIME": "node",
    "MongoDbAtlas": "mongodb+srv://<usuario>:<senha>@<cluster>/IBLUEIT?retryWrites=true&w=majority",
    "URL_API_IA": "http://127.0.0.1:8001"
  }
}
```

> O nome do banco (`IBLUEIT`) diferencia maiúsculas de minúsculas.

## 3. Serviço de IA (report-ai)

```bash
cd iblueit-server-side/report-ai
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
echo "GROQ_API_KEY=<sua-chave>" > .env     # opcional
```

## 4. Front-end

```bash
cd iblueit-health-Infocharts
npm install --legacy-peer-deps
cp .env.template .env
```

No `.env`, aponte para o back-end local:

```
REACT_APP_BASE_URL_I_BLUE_IT=http://localhost:7071/api
```

## 5. Subir tudo

Na raiz do repositório:

```bash
./start-dev.sh
```

| Serviço | Endereço |
|---|---|
| Front-end | http://localhost:3000 |
| Back-end | http://localhost:7071/api |
| Serviço de IA | http://localhost:8001 |

Os logs ficam em `/tmp/react.log`, `/tmp/func.log` e `/tmp/report-ai.log`. O Ctrl+C encerra os três serviços.

### Ou subir separadamente

```bash
# IA
cd iblueit-server-side/report-ai && source venv/bin/activate && uvicorn main:app --reload --port 8001
# Back-end
cd iblueit-server-side && func start --cors "*"
# Front-end
cd iblueit-health-Infocharts && npm start
```

## 6. Conferir

```bash
curl http://localhost:7071/api/pacients   # 403 "Chave de acesso inválida" → API e Mongo ok
curl http://localhost:8001/health         # {"status":"ok"} → IA ok
```

## Dados de teste

O script `iblueit-server-side/seed-test-data.js` cria pacientes e sessões sintéticas para demonstração.
