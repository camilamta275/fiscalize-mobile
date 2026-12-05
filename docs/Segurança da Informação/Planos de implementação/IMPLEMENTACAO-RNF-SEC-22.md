# Plano de implementação — RNF-SEC-22

## Requisito

As credenciais de integrações externas devem ficar somente em variáveis de
ambiente ou nos secrets da plataforma, nunca no código-fonte nem no bundle do
aplicativo. Cada credencial deve usar o menor privilégio possível e ter um
processo de rotação documentado, com periodicidade definida.

## Status atual

**Parcial.** O backend lê credenciais de variáveis de ambiente, `.env` está no
`.gitignore`, e o `.env.example` do mobile alerta que variáveis `EXPO_PUBLIC_`
ficam embutidas no bundle. O CI usa valores de teste. Ainda não há responsável
formal, inventário de permissões mínimas nem procedimento e periodicidade de
rotação documentados.

## Plano futuro

1. **Designar responsável:** definir uma pessoa/função de DevOps como
   responsável por administrar os secrets nas plataformas e coordenar
   alterações e rotações. Definir também quem assume em caso de ausência.
2. **Inventariar credenciais:** para cada integração, registrar identificador
   não secreto, finalidade, ambiente, plataforma de armazenamento, responsável,
   permissões atuais, periodicidade de rotação e datas da última/próxima rotação.
   Não registrar valores de secrets.
3. **Aplicar menor privilégio:** revisar permissões do usuário de banco, Redis,
   Resend, Expo e demais integrações; limitar cada chave às operações e
   ambientes necessários. Quando o fornecedor não oferecer escopos granulares,
   registrar a limitação e a decisão de risco.
4. **Definir a rotação:** estabelecer a periodicidade apropriada para cada
   credencial, considerando o fornecedor e o impacto operacional. Definir
   também rotação imediata após suspeita de exposição, desligamento de
   responsável ou mudança relevante de fornecedor/permissões.
5. **Documentar e testar o procedimento:** em ambiente de teste quando
   disponível, criar a nova credencial, atualizar o secret na plataforma,
   validar a integração e revogar a credencial antiga. Documentar o rollback e
   a forma de confirmar que a chave anterior deixou de funcionar.
6. **Revisar acesso e evidências:** limitar quem pode consultar ou editar
   secrets no GitHub e nas plataformas de produção; revisar periodicamente as
   permissões e manter registro de execução sem expor valores.

Para a passphrase dos backups, seguir o
[runbook de restauração](../operacao/RUNBOOK-RESTAURACAO-BACKUP.md): artefatos ainda
retidos continuam dependendo da chave usada para cifrá-los.

## Critérios de aceite

- existe responsável principal e substituto definidos para gestão dos secrets;
- todas as credenciais de produção constam no inventário sem seus valores;
- permissões mínimas foram verificadas ou limitações foram registradas como
  riscos aceitos;
- cada credencial possui periodicidade e procedimento de rotação definidos;
- ao menos uma rotação foi testada e registrada sem indisponibilidade
  inesperada;
- não há credenciais de produção no código, no bundle mobile ou nos logs.

## Referência

- [RNF-SEC-22 na auditoria](../requisitos%20e%20auditoria/AUDITORIA-REQUISITOS-SEGURANCA.md)
- [Requisitos de Segurança — v2](../requisitos%20e%20auditoria/Requisitos%20de%20Seguran%C3%A7a%20-%20v2.md)
