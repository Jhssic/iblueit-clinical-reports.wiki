# Deploy e CI/CD

## Onde está hospedado

Tudo na **Microsoft Azure**, resource group `rg-iblueit-clinical-reports`:

| Componente | Recurso |
|---|---|
| Back-end | Function App `iblueit-clinical-reports-api` |
| Serviço de IA | Container App `iblueit-report-ai` |
| Front-end | Container App `iblueit-frontend` (nginx servindo o build estático) |
| Imagens Docker | Azure Container Registry `iblueitclinicalreportsacr` |
| Banco | MongoDB Atlas |

## Pipelines (GitHub Actions)

| Workflow | Quando roda | Etapas |
|---|---|---|
| `sonarcloud.yml` | todo PR e push na `main` | instala o Python → `pytest` com cobertura (`coverage.xml`) → SonarCloud Scan |
| `main_iblueit-clinical-reports-api.yml` | push na `main` ou manual | job **build**: `npm install` → `npm run test` → zip · job **deploy** (`needs: build`): login OIDC → publica no Function App |
| `report-ai-deploy.yml` | push na `main` que altere `report-ai/**`, ou manual | login OIDC → build da imagem → push no ACR (tag = hash do commit) → atualiza o Container App |
| `frontend-deploy.yml` | push na `main` que altere o front, ou manual | build da imagem com a URL da API como `build-arg` → push no ACR → atualiza o Container App |

```mermaid
flowchart LR
    PR[Pull Request] --> S[SonarCloud<br/>pytest + cobertura + análise]
    M[merge na main] --> B[build + npm test]
    B -- passou --> D[deploy Function App]
    B -- falhou --> X[deploy não roda]
    M --> R[imagem report-ai → ACR → Container App]
    M --> F[imagem front → ACR → Container App]
```

**Se um teste falhar:** no back-end, o job `deploy` depende do `build` (`needs: build`) e não executa, então nada vai para produção. No SonarCloud, o check fica vermelho no PR.

**Disparo manual:** todos os workflows de deploy aceitam `workflow_dispatch` (aba Actions → *Run workflow*). Para deixar o deploy só manual, basta remover o gatilho `push`.

## Variáveis de ambiente em produção

Nenhum segredo fica no repositório.

| Onde | Variáveis |
|---|---|
| Function App → Variáveis de ambiente | `MongoDbAtlas`, `URL_API_IA` |
| Container App `iblueit-report-ai` → segredos | `GROQ_API_KEY`, `GROQ_MODEL` |
| Build do front (`build-args` no workflow) | `REACT_APP_BASE_URL_I_BLUE_IT`, embutida no JavaScript na hora do build |
| GitHub Secrets | `SONAR_TOKEN` e os IDs do login OIDC na Azure |

## Logs em produção

- Function App → **Log stream** (tudo o que passa por `context.log`, inclusive a auditoria `[AUDIT]`)
- Container App → **Log stream**

## Rollback

- **Container Apps (IA e front):** cada imagem leva o hash do commit como tag. Dá para reativar uma revisão anterior no portal (*Revisões*) ou apontar para a imagem antiga:
  ```bash
  az containerapp update -n iblueit-report-ai -g rg-iblueit-clinical-reports \
    --image iblueitclinicalreportsacr.azurecr.io/iblueit-report-ai:<sha-anterior>
  ```
- **Function App:** `git revert <commit>` na `main`; o workflow publica de novo a versão anterior.

## Observação sobre cold start

O Container App do serviço de IA escala para zero réplicas quando está ocioso. A primeira requisição depois de um tempo parado pode demorar. Por isso a Function tenta até 3 vezes, com timeout de 60s.
