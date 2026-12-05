# Plano de implementação e teste — RNF-SEC-17

## Requisito

O plano de continuidade deve definir e registrar RPO máximo de 24 horas e RTO
máximo de 4 horas para restabelecer a API e o banco de dados após um incidente
crítico. O RTO precisa ser medido em exercício de restauração e registrado no
runbook.

## Status

**IMPLEMENTAÇÃO FUTURA.** O backup diário está configurado e o Actions já
restaura os backups num Postgres temporário. Ainda não foi realizado e registrado
um exercício controlado que comprove o RPO e meça o tempo para recuperar a API
e o banco como um serviço utilizável.

## Objetivos e critérios

- **RPO (Recovery Point Objective):** perda máxima de dados tolerada. A meta é
  24 horas. No exercício, calcular a diferença entre o horário simulado do
  incidente e o horário do backup válido mais recente disponível para
  restauração.
- **RTO (Recovery Time Objective):** tempo máximo para restabelecer o serviço.
  A meta é 4 horas. Medir desde o início declarado do exercício de recuperação
  até a API estar funcional com o banco restaurado.
- **Resultado aprovado:** RPO observado de até 24 horas e RTO observado de até
  4 horas, com integridade da restauração verificada e evidências registradas.

## Plano de implementação

1. Designar responsável pelo exercício e confirmar acesso ao backup, à
   passphrase e ao ambiente isolado de recuperação.
2. Preparar um ambiente descartável, separado da produção, com a versão
   PostgreSQL compatível com a produção. Não usar o banco de produção como
   destino nem executar testes destrutivos nele.
3. Seguir o [runbook de restauração](../operacao/RUNBOOK-RESTAURACAO-BACKUP.md) para
   restaurar o artefato de produção no banco descartável.
4. Apontar uma instância isolada do backend para o banco restaurado e validar
   os serviços necessários à API. Incluir no tempo do RTO as etapas de
   provisionamento e configuração que seriam necessárias num incidente real.
5. Executar os testes de recuperação descritos abaixo, registrar horários e
   resultados no runbook e abrir ações corretivas caso alguma meta não seja
   atingida.
6. Remover o ambiente temporário e os dados restaurados após a validação,
   respeitando a política de acesso e retenção.

## Plano de teste

### Teste de RPO

1. Registrar em UTC o horário simulado do incidente.
2. Identificar o backup válido mais recente e registrar o horário de geração
   indicado pelo artefato e pela execução do Actions.
3. Calcular `RPO observado = horário do incidente - horário do backup`.
4. **Aprovar** se o resultado for de no máximo 24 horas; caso contrário,
   registrar falha e investigar a execução/agendamento dos backups.

O cenário deve ser simulado apenas para o cálculo e a restauração isolada; não
é necessário provocar falha nem alterar dados da produção.

### Teste de RTO e recuperação funcional

1. Iniciar o cronômetro quando o responsável declarar iniciado o exercício de
   recuperação, antes de provisionar ou configurar os recursos necessários.
2. Restaurar o backup no banco descartável e conectar a instância isolada do
   backend a esse banco.
3. Validar a integridade e o schema do banco, consultar `GET /health` e executar
   um login com uma conta de teste.
4. Parar o cronômetro quando a API e o banco estiverem utilizáveis. Registrar
   `RTO observado = horário final - horário inicial`.
5. **Aprovar** se o serviço estiver funcional em até 4 horas. Nunca apontar o
   backend de produção para o banco temporário nem restaurar sobre o banco em
   uso.

## Evidências a registrar no runbook

Para cada exercício, registrar:

- data, responsável e ambiente isolado usado;
- identificador do workflow/artefato e horário do backup selecionado;
- horário simulado do incidente e RPO observado;
- horário de início e fim do exercício e RTO observado;
- resultado das verificações de integridade, `/health` e login de teste;
- aprovação ou falha, observações e ações corretivas.

Não registrar URLs de conexão, passphrases, tokens, credenciais ou dados
pessoais no relatório.

## Periodicidade

Realizar o primeiro exercício controlado e, depois, repetir ao menos uma vez
por trimestre, conforme a RNF-SEC-18. O runbook recomenda mensalmente como
frequência operacional mais conservadora.

## Referências

- [RNF-SEC-17 na auditoria](../requisitos%20e%20auditoria/AUDITORIA-REQUISITOS-SEGURANCA.md)
- [Requisitos de Segurança — v2](../requisitos%20e%20auditoria/Requisitos%20de%20Seguran%C3%A7a%20-%20v2.md)
- [Runbook de restauração](../operacao/RUNBOOK-RESTAURACAO-BACKUP.md)
- [Workflow de backup](../../../.github/workflows/backup.yml)
