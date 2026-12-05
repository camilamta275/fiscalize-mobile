<!-- Created by AI. -->
<!-- Updated by AI. -->

# Segurança da Informação — guia da cadeira

Hub dos materiais da cadeira aplicados ao projeto Fiscalize Mobile. Use este
guia para entender o escopo, estudar os controles, localizar evidências e
acompanhar o trabalho ainda pendente. Para uma visão geral do produto, consulte
o [README do projeto](../../README.md).

## Roteiro de leitura

1. **Conheça os requisitos:** leia [Requisitos de Segurança — v2](requisitos%20e%20auditoria/Requisitos%20de%20Seguran%C3%A7a%20-%20v2.md).
2. **Entenda os controles implementados:** consulte a [arquitetura de autenticação e autorização](arquitetura/ARQUITETURA-AUTENTICACAO-AUTORIZACAO.md).
3. **Confira o que foi comprovado:** use a [auditoria dos requisitos](requisitos%20e%20auditoria/AUDITORIA-REQUISITOS-SEGURANCA.md), que é a referência para os status e suas evidências.
4. **Estude privacidade e terceiros:** veja a [Política de Privacidade](lgpd/POLITICA-DE-PRIVACIDADE.md), o [Plano de conformidade LGPD](lgpd/PLANO-CONFORMIDADE-LGPD.md) e o [inventário de fornecedores](lgpd/FORNECEDORES-E-TERCEIROS.md).
5. **Revise a resposta operacional:** siga o [runbook de restauração de backup](operacao/RUNBOOK-RESTAURACAO-BACKUP.md).
6. **Acompanhe as lacunas:** consulte somente os [planos de implementação abertos](#planos-de-implementa%C3%A7%C3%A3o-abertos).

## Mapa dos documentos

| Pasta | Conteúdo |
|---|---|
| [`requisitos e auditoria/`](requisitos%20e%20auditoria/) | Requisitos v2, avaliação por requisito e justificativa da RNF-SEC-12 |
| [`arquitetura/`](arquitetura/) | Fluxos e controles de autenticação e autorização |
| [`lgpd/`](lgpd/) | Política, plano de conformidade e fornecedores/terceiros |
| [`operacao/`](operacao/) | Procedimento de restauração e exercícios de backup |
| [`Planos de implementação/`](Planos%20de%20implementa%C3%A7%C3%A3o/) | Ações pendentes ou parcialmente concluídas |

## Como interpretar a auditoria

A auditoria é uma avaliação baseada nas evidências de código e operação
referenciadas em cada linha:

- **Atende:** há evidência suficiente para o escopo declarado.
- **Parcial:** parte do requisito está implementada ou ainda falta comprovação.
- **Não implementado:** o controle não está disponível no escopo avaliado.
- **Fora do escopo:** decisão do grupo; não deve ser tratado como tarefa aberta.
- **Sem requisito:** a numeração não corresponde a um requisito definido.
- **Não evidenciado:** não há evidência verificável para confirmar o controle.

Não altere um status apenas porque existe um plano ou uma descrição: registre a
evidência e as limitações. A auditoria aponta as pendências e os planos ativos
detalham como tratá-las.

## Planos de implementação abertos

Os planos de requisitos já atendidos foram removidos desta pasta. Os documentos
abaixo permanecem porque ainda há trabalho pendente ou parcialmente concluído:

- [RNF-SEC-05, 13, 14, 15 e 16](Planos%20de%20implementa%C3%A7%C3%A3o/IMPLEMENTACAO-RNF-SEC-05-13-14-15-16.md) — plano combinado; há pendências em criptografia em repouso, backup e disponibilidade.
- [Monitoramento externo da RNF-SEC-15](Planos%20de%20implementa%C3%A7%C3%A3o/IMPLEMENTACAO-RNF-SEC-15-DISPONIBILIDADE.md) — plano futuro para medir a disponibilidade mensal de 99,5% e guardar evidências auditáveis.
- [RNF-SEC-17](Planos%20de%20implementa%C3%A7%C3%A3o/IMPLEMENTACAO-RNF-SEC-17.md) — exercício controlado para medir RPO/RTO.
- [RNF-SEC-22](Planos%20de%20implementa%C3%A7%C3%A3o/IMPLEMENTACAO-RNF-SEC-22.md) — menor privilégio, responsáveis e rotação de credenciais.
- [RNF-SEC-23](Planos%20de%20implementa%C3%A7%C3%A3o/IMPLEMENTACAO-RNF-SEC-23.md) — validação prática dos planos de portabilidade.

## Cuidados de uso

- A Política de Privacidade é uma minuta acadêmica, não um documento aprovado
  para publicação ou aconselhamento jurídico.
- Não inclua senhas, tokens, chaves, URLs de conexão ou dados pessoais em
  evidências, exemplos ou registros.
- Não execute testes de DDoS contra produção; valide os controles apenas em
  ambiente autorizado e controlado.
- Ao concluir uma ação, atualize o plano correspondente e a auditoria com
  evidências verificáveis; preserve o histórico das decisões de escopo.
