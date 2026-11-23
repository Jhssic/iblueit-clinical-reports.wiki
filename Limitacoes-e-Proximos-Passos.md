# Limitações e Próximos Passos

Limitações conhecidas, registradas com transparência, e o que seria feito para resolvê-las.

## Herdadas do sistema original

| Limitação | Impacto | Próximo passo |
|---|---|---|
| A autenticação usa um token próprio (`gameToken`, gerado com UUID), e não JWT. A expiração de 2h só é controlada no front-end. | Um token vazado continua válido no servidor. | Migrar para JWT assinado com `exp` validado no back-end, como previsto na RFC. |
| Só contas `Administrator` têm senha com hash (bcrypt). | Senhas de outros perfis ficam em texto puro no banco. | Aplicar bcrypt a todos os perfis e migrar as senhas existentes. |
| Não existe vínculo terapeuta→paciente. | Qualquer terapeuta autenticado vê todos os pacientes (modelo de equipe compartilhada do sistema original). | Adicionar `therapistId` ao paciente e filtrar as consultas por ele. |
| Dependências antigas no back-end (`mongoose 5.9.2`). | Exige configuração específica do ambiente local. | Atualizar o mongoose e o runtime do Node. |

## Do próprio módulo

| Limitação | Próximo passo |
|---|---|
| **Isolation Forest:** o modelo é treinado incluindo a sessão que está sendo avaliada, e a anomalia dispara também quando o desvio é uma melhora (apontado no review do PR #15). | Treinar só com o histórico anterior (`fit(X[:-1])`) e alertar apenas quando a métrica piora. |
| **Sensibilidade da anomalia:** o back-end limita o valor entre 1 e 50, mas a tela e o validator aceitam qualquer número. | Alinhar o intervalo no validator, na tela e no modelo. |
| Alguns mapeamentos de métricas são aproximações dos campos disponíveis no MongoDB e precisam ser confirmados contra as Tabelas 26 e 27 de Dias (2024). | Validar com os fisioterapeutas do grupo parceiro. |
| `SpO2min` não tem fonte de dado no ecossistema (não há integração com oxímetro). | Tratado como dado ausente (FA02); depende de uma integração futura. |
| A branch `main` não tem proteção: o Quality Gate do Sonar avisa, mas não bloqueia o merge. | Ativar *require status checks* na `main`. |
| Sem testes automatizados no front-end. | Testes de componente da tela de relatório (React Testing Library). |
| Sem auditoria formal de acessibilidade (axe, Lighthouse). | Rodar e corrigir os achados. |
| Validação com fisioterapeutas (KPI Likert ≥ 4,0) ainda em andamento. | Aplicar a avaliação com pelo menos dois profissionais do grupo parceiro. |
