# Plano de saída por fornecedor — RNF-SEC-23

## Status

**Plano documentado; migrações ainda não executadas.** Os procedimentos abaixo
orientam uma saída controlada de cada dependência. Os fornecedores alternativos
não foram escolhidos, e a configuração Docker do backend ainda não teve a
imagem construída neste ambiente.

## Regras gerais de migração

1. Identificar o incidente ou motivo de saída, o responsável e o serviço
   afetado. Não alterar produção antes de validar o destino em ambiente isolado.
2. Inventariar dados, endpoints, secrets e integrações dependentes. Não registrar
   valores de secrets no plano, em tickets ou em logs.
3. Exportar dados em formatos portáveis e cifrados quando aplicável; validar
   integridade e permissões antes de mudar tráfego.
4. Definir critérios de aceite e rollback antes do cutover. Manter o serviço
   antigo disponível e sem alterações incompatíveis até aprovar o destino.
5. Após o aceite, revogar credenciais antigas e solicitar a exclusão dos dados
   no fornecedor anterior conforme os termos aplicáveis; guardar evidência da
   conclusão.

## Planos por fornecedor

### Render — hospedagem do backend

- **Saída:** construir a imagem a partir do [Dockerfile](../../../backend/Dockerfile)
  e validar o [Compose local](../../../backend/docker-compose.yml); provisionar
  um serviço compatível com containers; cadastrar os secrets e variáveis na
  plataforma de destino; configurar porta, domínio e health check.
- **Validação e rollback:** testar `/health`, login de teste e operações
  essenciais no destino; só então alterar DNS/tráfego. Manter o serviço Render
  disponível durante a janela de observação e reverter DNS/configuração se os
  testes falharem.
- **Pendente:** build da imagem e exercício de deploy em plataforma alternativa.

### Neon — PostgreSQL principal da API

- **Saída:** criar um PostgreSQL compatível no destino; gerar backup lógico
  cifrado com o procedimento de `ops/backup/`; restaurar no destino; aplicar ou
  conferir migrations e atualizar `DATABASE_URL` por secret.
- **Validação e rollback:** comparar schema, migrations, contagens e consultas
  funcionais; validar a API apontada ao destino antes do cutover. Planejar
  janela de escrita controlada para evitar divergência de dados. Manter o Neon
  preservado até aprovar a migração; reverter a conexão somente se os dados
  permanecerem consistentes.
- **Pendente:** testar restauração/migração fora do Neon e documentar RPO/RTO
  observado.

### Neon — banco do ETL

- **Saída:** decidir se é mais seguro reconstruir as tabelas derivadas a partir
  das fontes do ETL ou exportá-las com `pg_dump`; provisionar PostgreSQL
  compatível e mudar `ETL_DATABASE_URL`.
- **Validação e rollback:** conferir schema, período coberto, unidades e
  contagens dos dados; validar as consultas do dashboard. Manter o banco Neon
  antigo até as consultas no destino serem aprovadas e então reverter a
  connection string caso ocorram erros.
- **Pendente:** confirmar política de backup e recuperação desse banco e testar
  a reconstrução no destino.

### Resend — envio de e-mail/OTP

- **Saída:** escolher um provedor de e-mail transacional compatível; verificar
  domínio/remetente; adaptar o transporte de `otpService` se a API não for
  compatível; cadastrar a nova credencial como secret e atualizar a
  configuração do remetente.
- **Validação e rollback:** enviar OTP em ambiente de teste, verificar entrega,
  expiração e uso único; fazer canário em produção. Manter a chave anterior
  durante a janela de rollback e revogá-la após confirmar a entrega no novo
  serviço.
- **Pendente:** selecionar o substituto e comprovar o fluxo de OTP.

### Expo — push notifications e builds EAS

- **Saída:** tratar push e builds como dependências distintas. Para push, escolher
  Expo Push Service ou integração direta com APNs/FCM; se mudar o serviço,
  atualizar o registro de tokens no app/backend, pois não se deve presumir que
  tokens do provedor atual sejam portáveis. Para builds, preservar
  identificadores e credenciais de assinatura e preparar um pipeline alternativo
  de build.
- **Validação e rollback:** testar instalação/atualização e notificações em
  Android e iOS, incluindo nova associação de dispositivos quando necessária.
  Publicar a atualização do app antes de desativar o fluxo antigo e manter a
  configuração anterior até a adoção ser suficiente.
- **Pendente:** definir se a saída será apenas do serviço de push ou também do
  EAS e testar a distribuição de uma build alternativa.

### GitHub — repositórios, Actions, Pages e artefatos

- **Saída:** espelhar o histórico Git em outro host; recriar workflows de CI e
  backup no executor de destino; migrar os relatórios Pages e baixar/transferir
  apenas os artefatos necessários, mantendo backups cifrados.
- **Validação e rollback:** cadastrar secrets diretamente no novo cofre, nunca
  copiá-los por logs; executar testes, backup e restore no destino; conferir
  permissões e acesso aos relatórios antes de tornar o espelho principal.
  Preservar o repositório antigo em modo somente leitura durante a transição.
- **Pendente:** selecionar host e CI alternativos e testar os workflows de
  backup/restore.

### Redis — cache e rate limiting (provedor atual a identificar)

- **Saída:** identificar primeiro o provedor e a topologia atuais; provisionar
  Redis compatível, configurar TLS/ACL suportados e atualizar `REDIS_URL` como
  secret. Cache e contadores podem ser recriados, mas a mudança pode reiniciar
  limites temporariamente.
- **Validação e rollback:** testar conectividade, cache e contadores
  compartilhados; observar `/health` e respostas de rate limiting. Manter a URL
  antiga até aprovar a conexão e restaurá-la como rollback em caso de falha.
- **Pendente:** confirmar provedor, região e modo de autenticação atuais.

### ViaCEP — consulta de CEP

- **Saída:** substituir o endpoint por outro serviço de consulta ou manter o
  preenchimento manual do endereço como alternativa; isolar a URL do serviço
  para facilitar a troca.
- **Validação e rollback:** testar CEP válido, inválido, timeout e resposta
  indisponível; garantir que o cadastro manual continua funcionando. Reverter
  a URL se o novo serviço retornar dados incompletos.
- **Pendente:** escolher alternativa somente se a disponibilidade ou os termos
  do serviço atual exigirem a saída.

### Open-Meteo e IBGE — fontes do ETL

- **Saída:** identificar para cada dataset uma fonte substituta ou decidir
  reconstruir somente os dados que ainda sejam necessários; adaptar os
  conectores do ETL mantendo formatos e unidades explícitos.
- **Validação e rollback:** comparar cobertura temporal, unidades, códigos
  geográficos e amostras históricas; executar o ETL em staging antes de publicar
  dados substitutos. Manter a última carga válida até os dados novos passarem.
- **Pendente:** registrar licença/termos aplicáveis e alternativas por dataset.

### unpkg — CDN do Swagger UI

- **Saída:** hospedar localmente no backend os assets do Swagger UI ou incluí-los
  como dependência versionada, removendo a requisição ao CDN externo.
- **Validação e rollback:** testar `/docs` e `/docs.json` sem acesso ao CDN e
  verificar que a especificação continua sendo servida. Reverter para os assets
  anteriores se a interface local falhar.
- **Pendente:** testar a versão self-hosted em ambiente isolado.

### Docker Hub — imagens de containers

- **Saída:** espelhar as imagens necessárias (por exemplo, PostgreSQL e Redis)
  em um registro OCI alternativo; atualizar referências no Compose e nos
  workflows. Fixar versões e, quando aplicável, digests para tornar o conteúdo
  reproduzível.
- **Validação e rollback:** puxar as imagens espelhadas e executar os testes de
  Compose e backup/restore antes de alterar os consumidores. Manter referências
  originais até confirmar compatibilidade.
- **Pendente:** escolher o registro alternativo e validar o espelhamento.

### Registro npm — dependências JavaScript

- **Saída:** configurar um registro npm compatível ou mirror; preservar nomes,
  versões e integridade das dependências; revisar qualquer pacote que dependa de
  URL específica do registro.
- **Validação e rollback:** instalar/buildar/testar usando apenas o registro de
  destino em CI e comparar os artefatos. Manter o registry anterior configurável
  para rollback.
- **Pendente:** validar lockfiles versionados e testar uma instalação pelo
  registro alternativo.

## Critérios para concluir a RNF-SEC-23

- existe plano de saída para cada dependência listada no inventário;
- o build Docker do backend conclui e sobe com as dependências locais esperadas;
- ao menos uma migração de teste é realizada sem afetar produção, com dados,
  funcionalidades e rollback verificados;
- cada saída registra responsável, data, destino, evidências e decisão sobre
  dados/credenciais no fornecedor anterior.

## Referências

- [Inventário de fornecedores](../lgpd/FORNECEDORES-E-TERCEIROS.md)
- [Auditoria RNF-SEC-23](../requisitos%20e%20auditoria/AUDITORIA-REQUISITOS-SEGURANCA.md)
- [Requisitos de Segurança — v2](../requisitos%20e%20auditoria/Requisitos%20de%20Seguran%C3%A7a%20-%20v2.md)
