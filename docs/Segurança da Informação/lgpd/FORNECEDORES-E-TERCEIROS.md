<!-- Created by AI. -->
<!-- Updated by AI. -->

# Fornecedores e terceiros identificados no código

Insumo para o documento de **Gestão de fornecedores** e para as RNFs
derivadas dele. Levantamento feito durante a implementação das RNF-SEC-05, 13,
15 e 16 (ver
[IMPLEMENTACAO-RNF-SEC-05-13-14-15-16.md](../Planos%20de%20implementa%C3%A7%C3%A3o/IMPLEMENTACAO-RNF-SEC-05-13-14-15-16.md)).

A lista registra o que aparece no código/configuração e as confirmações
operacionais disponíveis. O responsável pelo serviço confirmou que o backend
de produção usa o plano Free da Render. Região, contrato e certificações dos
fornecedores continuam sem verificação.

| Fornecedor | Uso no Fiscalize | Onde aparece | Dados que recebe |
|---|---|---|---|
| **Render (plano Free confirmado para o backend)** | Hospedagem e deploy do backend (web service) | `backend/README.md` (seção Deploy), `backend/package.json` (`start`) | Todo o tráfego da API; variáveis de ambiente (segredos) |
| **Neon (banco principal, confirmado pelo responsável)** | PostgreSQL de produção (`DATABASE_URL`) | `backend/src/config/prisma.ts` | Todos os dados pessoais e as denúncias |
| **Neon** | Banco do ETL (`ETL_DATABASE_URL`), lido pelo dashboard | `backend/.env.example`, `backend/src/services/etlDashboardService.ts` | Dados agregados do ETL (população, clima) |
| **Resend** | Envio dos códigos OTP do 2FA por e-mail | `backend/src/services/otpService.ts`, `RESEND_API_KEY`, `OTP_EMAIL_FROM` | E-mail do usuário e código OTP |
| **Expo** | Notificações push (`exp.host`) e build do app (EAS) | `backend/src/services/notificationService.ts`, `mobile/eas.json` | Token de push do aparelho e texto da notificação |
| **GitHub** | Código (repositórios públicos), CI, GitHub Pages dos relatórios e, provisoriamente, os backups cifrados | `.github/workflows/` | Código; backups cifrados; secrets do Actions |
| **Redis** (provedor a confirmar; conexão em produção observada) | Cache de métricas e rate limiting | `backend/src/config/redis.ts`, `REDIS_URL`; `/health` reportou `redis=connected` em 05/12/2026 | Contadores por IP e cache de métricas |

Outros terceiros encontrados durante o levantamento:

| Fornecedor | Uso | Onde aparece |
|---|---|---|
| ViaCEP | Consulta de endereço por CEP no cadastro do app | `mobile/src/services/address-service.ts` |
| Open-Meteo e IBGE | Fontes de dados públicos do ETL | `etl/src/` |
| unpkg (CDN) | Carrega o Swagger UI da página `/docs` | `backend/src/config/swagger.ts` |
| Docker Hub (imagem `postgres`) e registro npm | Dependências de build, CI e backup | Workflows e `package.json` |

Os passos de saída e validação para cada fornecedor estão no
[plano de saída da RNF-SEC-23](../Planos%20de%20implementa%C3%A7%C3%A3o/IMPLEMENTACAO-RNF-SEC-23.md).

## Segurança oferecida pelo Render

O backend de produção (`fiscalize-backend.onrender.com`) roda em um *web
service* do Render; o responsável confirmou o plano Free em 05/12/2026. A
documentação pública do Render é usada abaixo para registrar os controles da
plataforma. Região, contrato e certificações continuam pendentes de verificação
(RNF-SEC-20 e RNF-SEC-23).

| Controle | O que o Render fornece | Como o Fiscalize usa |
|---|---|---|
| HTTPS | Certificado TLS gerenciado e renovado automaticamente, com redirecionamento de HTTP para HTTPS | Atende a exigência de HTTPS em produção; o código não impõe HTTPS (lacuna L9), a plataforma faz |
| Proteção de borda | [Proteção DDoS automática via Cloudflare para todos os Web Services, inclusive no plano gratuito](https://render.com/docs/ddos-protection) | Associada ao serviço de produção `fiscalize-backend.onrender.com`; complementa o rate limiting. Não comprova WAF/regras customizadas nem imunidade contra qualquer DDoS (RNF-SEC-12) |
| Logs | Logs de aplicação disponíveis no Dashboard e pela [API de logs](https://api-docs.render.com/reference/list-logs); a retenção depende do plano do workspace | Em 05/12/2026, a API retornou logs de aplicação do `fiscalize-backend`, confirmando a coleta dos logs em `stdout`. Não houve falha de login em produção disponível para comprovar um evento `login_falha`; a consulta não foi paginada para determinar a retenção total (RNF-SEC-16) |
| Segredos | Variáveis de ambiente e *secret files* por serviço, fora do código | `DATABASE_URL`, `JWT_SECRET`, `RESEND_API_KEY` e demais credenciais (RNF-SEC-22) |
| Disponibilidade | *Health check* (`/health`), reinício automático em falha e deploy com rollback | Apoia o SLA de 99,5% (RNF-SEC-15) |
| Banco gerenciado | Render Postgres com criptografia em repouso e backups automáticos (retenção depende do plano) | Não usado para o banco principal: a produção está no Neon. Verificar no Neon o plano, a retenção de backups e as condições de recuperação |
| Rede privada | Comunicação interna entre serviços do mesmo workspace | Usar para banco e Redis, se hospedados no Render |
| Conformidade | DPA/termos e certificações disponíveis ainda não verificados para a conta | Risco formalmente aceito no registro da RNF-SEC-20 abaixo |

Em 05/12/2026, a resposta de `https://fiscalize-backend.onrender.com/health`
informada pela equipe mostrou `environment=production`, `database=connected` e
`redis=connected`. O responsável também confirmou `TRUST_PROXY=1`. O health
check confirma a conexão do Redis naquele momento, mas não valida contadores
compartilhados entre várias instâncias. Não foi executado ataque DDoS real.

O que o Render **não** substitui: a criptografia dos backups cifrados em
`ops/backup/` (AES-256, feita por nós), a validação de entradas e a
autenticação. O Helmet no backend define os headers de segurança HTTP; o
Render não os adiciona.

## Riscos aceitos — RNF-SEC-20

Em 05/12/2026, os termos/DPA dos fornecedores abaixo ainda não estavam
verificados e nenhum link de evidência foi anexado. Por decisão do responsável,
os riscos ficam formalmente aceitos enquanto os termos não forem verificados.
Isso não significa que os DPAs foram obtidos ou que as regiões de tratamento
foram confirmadas.

| Fornecedor | Termos / DPA | Status | Risco registrado | Responsável |
|---|---|---|---|---|
| Render | Não verificado; link não anexado | **Risco aceito** | Termos de tratamento, salvaguardas e região do serviço não verificados | Raphael Miranda |
| Neon (banco principal e ETL) | Não verificado; link não anexado | **Risco aceito** | Termos de tratamento, salvaguardas e região dos bancos não verificados | Raphael Miranda |
| Resend | Não verificado; link não anexado | **Risco aceito** | Termos de tratamento, salvaguardas e região do serviço não verificados | Raphael Miranda |
| Expo | Não verificado; link não anexado | **Risco aceito** | Termos de tratamento, salvaguardas e região do serviço não verificados | Raphael Miranda |
| GitHub | Não verificado; link não anexado | **Risco aceito** | Termos de tratamento, salvaguardas e região do serviço não verificados | Raphael Miranda |
| Redis (provedor a confirmar) | Não verificado; link não anexado | **Risco aceito** | Provedor, termos de tratamento e região não confirmados | Raphael Miranda |
