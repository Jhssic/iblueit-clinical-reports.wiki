# Testes e Qualidade

A linha de IA não tem meta obrigatória de cobertura. Os testes foram concentrados onde está o maior risco: **as regras de alerta clínico** e **a validação do resultado da IA**.

## Testes automatizados

### Back-end (Node) — 10 testes
Arquivo: `iblueit-server-side/shared/alertEvaluation.test.js` · usa o test runner nativo do Node (`node:test`).

| Regra | O que é verificado |
|---|---|
| Deterioração consecutiva | dispara com queda em todas as sessões da janela; não dispara se uma sessão quebrar a sequência; não dispara sem sessões suficientes |
| Queda percentual | dispara ao **atingir** o limiar; não dispara abaixo dele; não divide por zero; não dispara com uma única sessão |
| Abaixo do valor | dispara abaixo do limiar; não dispara no limiar ou acima; não dispara sem sessões |

```bash
cd iblueit-server-side && npm test
```

### Serviço de IA (Python) — 26 testes
Pasta: `iblueit-server-side/report-ai/` · pytest.

| Arquivo | Testes | O que cobre |
|---|---|---|
| `test_narrative.py` | 18 | cálculo de tendência, checagem de coerência (pega contradição entre texto e número; não acusa quando o texto bate), checagem de siglas, Borg arredondado, evolução contra a avaliação inicial, fallback quando o LLM falha ou não devolve JSON |
| `test_anomaly_detection.py` | 4 | recusa com histórico curto, sessão dentro do padrão, sessão fora do padrão, limite mínimo de sessões |
| `test_main.py` | 4 | endpoints `/health`, `/generate-report` e `/detect-anomaly` (TestClient do FastAPI) |

As chamadas ao LLM são **simuladas** (`monkeypatch`), então os testes não dependem de internet nem consomem a API.

```bash
cd iblueit-server-side/report-ai
source venv/bin/activate
pytest -v
pytest --cov=. --cov-report=term   # com cobertura
```

### Front-end
Não há testes automatizados no front-end.

## Análise estática — SonarCloud

- Roda em todo PR e em todo push na `main` (`.github/workflows/sonarcloud.yml`).
- O CI gera o `coverage.xml` do serviço de IA e envia ao Sonar para o cálculo de *Coverage on New Code*.
- Correções motivadas pelo Sonar: extração da checagem de permissão duplicada para `requireClinicalStaff`, ajustes de segurança nos Dockerfiles (usuário não root, dependências com hash fixo) e problemas BLOCKER e VULNERABILITY.

## Revisão de código

Os PRs passam por revisão de colegas do squad. Exemplo: o PR #15 (detecção de anomalia) recebeu revisão com pedido de mudança relacionada a critério clínico. Os pontos levantados estão registrados em [Limitações e Próximos Passos](Limitacoes-e-Proximos-Passos).

## Validação com usuário

Piloto do relatório com o professor orientador. O feedback foi incorporado no PR #20 (ver [Pipeline de IA](Pipeline-de-IA)).
