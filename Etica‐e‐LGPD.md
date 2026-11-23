# Ética e LGPD

O sistema lida com **dados de saúde**, que a LGPD classifica como dados pessoais sensíveis (art. 5º, II). As medidas abaixo foram implementadas no código.

## Base legal

Pesquisa científica e tutela da saúde — LGPD art. 11, II, alíneas "b" e "c". O projeto está vinculado ao grupo de pesquisa em reabilitação respiratória da UDESC.

## Minimização e anonimização dos dados enviados à IA

O LLM é um serviço externo, então **nenhum dado de identificação direta sai do back-end**:

| Enviado ao serviço de IA | Nunca enviado |
|---|---|
| Código `PAC-XXXX` (4 últimos caracteres do id) | Nome |
| Condição clínica, sexo, peso, altura | CPF, data de nascimento |
| Métricas numéricas agregadas do período | O `pacientId` real |

Código: `iblueit-server-side/GenerateClinicalReport/index.js`, bloco comentado como **RNF03**.

## Direito de eliminação (LGPD art. 18) em duas etapas

1. **Arquivar** (RN05): ação padrão e reversível. O relatório sai da listagem ativa, mas o histórico clínico continua preservado para auditoria.
2. **Excluir definitivamente:** só é permitido sobre um relatório **já arquivado**, o que evita exclusão acidental com um clique. O log de auditoria é gravado antes da exclusão, e os `AlertRecord` vinculados são removidos junto.

Código: `ArchiveClinicalReport/` e `DeleteClinicalReport/`.

## Controle de acesso

Apenas usuários com perfil `Administrator` ou `Therapist` acessam relatórios clínicos (RN01, função `requireClinicalStaff` em `shared/utils.js`). Toda consulta é filtrada pelo paciente, e as operações de arquivar e excluir conferem o relatório **e** o paciente juntos.

## Rastreabilidade

Toda geração, arquivamento e exclusão grava um log de auditoria (`[AUDIT]`) com o relatório, o paciente, o usuário responsável e a data e hora (RF12).

## Responsabilidade clínica

- O texto da IA é **sugestivo**, nunca prescritivo. Todo relatório exibe: *"Este relatório foi gerado automaticamente por IA e deve ser revisado pelo profissional responsável antes de ser incorporado ao prontuário clínico."* (RN03)
- O sistema **não substitui o prontuário eletrônico** oficial (Lei 13.787/2018). É uma ferramenta de apoio que o profissional revisa.
- Para reduzir o risco de **alucinação**, o texto é conferido automaticamente contra os números, e contradições são sinalizadas na tela (ver [Pipeline de IA](Pipeline-de-IA)).
- O Isolation Forest se recusa a classificar com histórico curto, evitando alertas clínicos sem base estatística.
- Na falta de dados mínimos, a IA não é acionada, para não gerar um relatório sem fundamento.

## Pontos em aberto

Ver [Limitações e Próximos Passos](Limitacoes-e-Proximos-Passos): autenticação herdada sem expiração no servidor, senhas sem hash para perfis não administradores e ausência de vínculo terapeuta→paciente.
