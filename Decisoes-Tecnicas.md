# Decisões Técnicas

Registro das principais decisões (no formato de ADR resumido) e das mudanças em relação à RFC original.

---

### ADR-01 — Integrar ao ecossistema existente em vez de criar um sistema paralelo
**Contexto:** a RFC v1.1 previa um sistema separado: back-end FastAPI, PostgreSQL, autenticação JWT própria e deploy no Railway ou Render.
**Decisão:** implementar o módulo dentro do I Blue It 5.0, reaproveitando o front React (Health InfoCharts), o back-end em Azure Functions e o MongoDB Atlas.
**Motivo:** os dados do jogo já estavam no MongoDB e os fisioterapeutas já usavam a plataforma. Um sistema paralelo exigiria duplicar e sincronizar dados entre dois bancos e obrigaria o profissional a usar outra ferramenta.
**Consequência:** passei a herdar limitações do sistema original (Node e mongoose antigos, modelo de autenticação próprio), registradas em [Limitações](Limitacoes-e-Proximos-Passos).

### ADR-02 — Serviço de IA separado, em Python
**Decisão:** criar o `report-ai` (FastAPI) em vez de chamar o LLM direto de dentro da Azure Function em Node.
**Motivo:** o ecossistema de ML (scikit-learn para o Isolation Forest) é maduro em Python. Separado, o serviço é testado de forma isolada com pytest e tem deploy independente em container.
**Consequência:** mais um serviço para hospedar. Como ele escala para zero quando ocioso, foi necessário tratar o cold start (ADR-07).

### ADR-03 — Groq como provedor de LLM
**Decisão:** Groq com o modelo `openai/gpt-oss-20b`, no lugar de Claude Haiku ou GPT-4o-mini (previstos na RFC).
**Motivo:** os provedores previstos exigem billing com cartão de crédito, inviável para um projeto acadêmico sem orçamento. O Groq tem tier gratuito e API compatível com o SDK da OpenAI.
**Consequência:** trocar de provedor depende só de `base_url`, `GROQ_API_KEY` e `GROQ_MODEL`. Modelos gratuitos são menos estáveis, o que motivou o fallback (ADR-04).

### ADR-04 — Fallback por template determinístico
**Decisão:** sem chave de API, ou quando o LLM falha ou responde em formato inválido, o texto é gerado por template com os números reais.
**Motivo:** o fisioterapeuta não pode ficar sem relatório por causa de um serviço externo. Além disso, o projeto roda e é testado sem chave.

### ADR-05 — Verificação de coerência do texto gerado
**Decisão:** comparar o texto do LLM com a tendência calculada dos números e checar a expansão das siglas.
**Motivo:** em testes, o modelo descreveu EB como "Excesso de Breathe" (o correto é Escala de Borg). Num documento clínico, uma afirmação errada é grave.
**Implementação:** o prompt passou a enviar sigla, nome completo e unidade (`METRIC_LABELS`, commit `fca88ff`), e o resultado é conferido por `_check_coherence` e `_check_acronym_expansions`.

### ADR-06 — Isolation Forest por paciente para detectar anomalias
**Decisão:** treinar um modelo por paciente, com o histórico dele, em vez de um modelo global ou de um limiar fixo.
**Motivo:** o "normal" muda de paciente para paciente, e o algoritmo encontra desvios que uma regra fixa por métrica não pega. Com menos de 6 sessões, o modelo não classifica.

### ADR-07 — Tentativas e timeout na chamada da IA
**Decisão:** até 3 tentativas com timeout de 60s (commits `985977e` e `e3d22b4`).
**Motivo:** o Container App escala para zero e o ingress da Azure corta a requisição em cerca de 30s enquanto o container acorda. Uma segunda tentativa normalmente já o encontra pronto.

### ADR-08 — Filtrar sessões por `playFinish`, e não por `created_at`
**Contexto (bug):** o sistema dizia "dados insuficientes" para períodos em que o paciente tinha jogado.
**Causa:** o filtro usava `created_at` (data de chegada no banco), mas o jogo envia os logs com atraso, às vezes de dias.
**Decisão:** filtrar e ordenar pela data real da sessão, `playFinish` (commit `79196b9`, PR #11).

### ADR-09 — Evolução comparada à avaliação inicial
**Contexto:** a primeira versão comparava cada relatório com o período anterior.
**Decisão:** após o piloto com o professor orientador, a seção "Evolução" passou a comparar com a **avaliação inicial** do paciente (primeiro relatório do dispositivo), um marco fixo de todo o acompanhamento (PR #20, commit `75b8485`).

### ADR-10 — PDF gerado no front-end
**Decisão:** jsPDF + jspdf-autotable no navegador, no lugar do WeasyPrint previsto na RFC.
**Motivo:** gera texto real no PDF (não captura de tela) sem acrescentar dependências nativas ao deploy.

### ADR-11 — Exclusão em duas etapas (arquivar → excluir)
**Decisão:** arquivar é a ação padrão; excluir definitivamente só é possível sobre um relatório arquivado.
**Motivo:** equilibrar a preservação do histórico clínico (RN05) com o direito de eliminação da LGPD (art. 18).

### ADR-12 — Deploy em containers com login OIDC
**Decisão:** front (nginx) e serviço de IA em Azure Container Apps, com imagens no Azure Container Registry marcadas com o hash do commit, e login do GitHub Actions na Azure via OIDC.
**Motivo:** nenhuma senha guardada no repositório, e voltar versão é só apontar para uma imagem anterior.
