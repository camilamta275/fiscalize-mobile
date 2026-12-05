<!-- Created by AI. -->

# Plano futuro — monitoramento externo da RNF-SEC-15

| Item | Estado |
|---|---|
| Requisito | RNF-SEC-15 — disponibilidade mensal mínima de 99,5% |
| Situação | **Implementação futura — monitor externo não configurado nem evidenciado** |
| Escopo deste plano | Medir a disponibilidade da API pública de produção e produzir evidências mensais |
| Fora do escopo | Garantir disponibilidade por alteração de código, mudar de provedor ou declarar cumprimento antes de haver medições |

## Objetivo

Planejar a adoção de uma verificação independente da hospedagem do backend,
para detectar indisponibilidade da API e manter evidências que permitam avaliar
a meta de 99,5% em cada mês. O monitoramento mede o serviço; por si só, não
garante que a meta será alcançada.

## Situação atual

- O backend tem `GET /health`, que verifica dependências e retorna sucesso ou
  falha. A documentação do backend também descreve esse endpoint como o health
  check usado pela hospedagem.
- Não há evidência de um serviço externo configurado para consultar o endpoint,
  alertar o grupo e manter relatórios mensais.
- A existência do health check da plataforma, dos backups ou dos logs não
  substitui a medição externa do SLA.

## Plano de trabalho futuro

1. **Definir a medição.** Confirmar com o grupo que a medição cobre a API pública
   de produção, o horário aplicável, o tratamento de manutenção planejada e
   como falhas isoladas serão distinguidas de incidentes. Não excluir períodos
   do cálculo sem uma regra aprovada e documentada.
2. **Escolher o monitor.** Comparar serviços que executem sondagens fora da
   infraestrutura do Render, permitam verificações HTTPS periódicas, histórico
   consultável, exportação mensal e alertas. Avaliar também termos, privacidade,
   retenção e limites do plano antes de selecionar um fornecedor. A escolha
   permanece pendente do grupo.
3. **Configurar a verificação.** Monitorar a URL pública de produção em
   `GET /health`, inicialmente a cada minuto, de mais de uma região se o
   serviço escolhido permitir. Considerar saudável somente uma resposta HTTP
   200 dentro do timeout configurado; respostas diferentes de 200 e timeouts
   devem ser registrados como falha. A política para confirmar um incidente e
   reconhecer recuperação deve ser documentada para reduzir falsos alarmes.
4. **Configurar alertas.** Direcionar notificações de falha e recuperação a um
   canal acompanhado pelo grupo. Validar o envio usando a função de teste do
   monitor, sem provocar indisponibilidade na produção.
5. **Executar um período piloto.** Conferir se as sondagens chegam de fora do
   Render, se o endpoint não expõe dados sensíveis e se falhas e recuperações
   aparecem corretamente no histórico. Corrigir a configuração antes de usar
   os dados como evidência.
6. **Produzir e revisar a evidência mensal.** Ao fim de cada mês, exportar o
   relatório de disponibilidade e o histórico de incidentes. Registrar o
   período, fuso horário, endpoint, frequência, regiões, regra de falha,
   indisponibilidade acumulada e cálculo final. Guardar os arquivos em local
   controlado do projeto, sem credenciais, tokens ou dados pessoais.

## Cálculo e evidência

Usar a duração real do mês como denominador:

`disponibilidade (%) = 100 × (minutos elegíveis − minutos indisponíveis) ÷ minutos elegíveis`

Como referência, 99,5% permite até **3 h 36 min** de indisponibilidade em um
mês de 30 dias e **3 h 43 min 12 s** em um mês de 31 dias. O relatório deve
explicar a regra usada para converter falhas de sondagem em minutos
indisponíveis; a contagem simples de respostas bem-sucedidas, sem essa regra,
não é suficiente para uma comparação auditável.

Para cada mês, preservar o relatório exportado e o registro de incidentes
correspondente. Não declarar cumprimento da meta antes de existir um mês
completo de medições e evidência revisável.

## Critérios para considerar a implementação concluída

- O monitor é independente da hospedagem do backend e verifica o endpoint
  público de produção na frequência e nas regiões documentadas.
- Os alertas de indisponibilidade e recuperação foram testados sem interromper
  a produção.
- O grupo consegue exportar o histórico e o relatório mensal, com os dados
  necessários para refazer o cálculo.
- Existe pelo menos um mês completo de evidências revisado e classificado
  contra a meta de 99,5%; o resultado pode ficar abaixo da meta.
- A auditoria e este plano foram atualizados com o fornecedor escolhido, a
  configuração efetiva, as limitações e os links para as evidências.

Até esses critérios serem atendidos, o monitoramento externo e a comprovação
mensal permanecem **implementação futura**, e a RNF-SEC-15 não deve ser marcada
como plenamente atendida por causa deste plano.
