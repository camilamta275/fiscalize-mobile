# Avaliação Final - Grupo G3

O G3 entregou o **Fiscalize Mobile**, app Expo/React Native (TypeScript, Expo Router) para registro e acompanhamento de ocorrências urbanas em Pernambuco, com os perfis Cidadão e Gestor. O app consome uma API REST Express/Prisma/PostgreSQL, incluída como submódulo em `backend/` e publicada no Render. A autenticação usa SecureStore com refresh token rotativo e MFA por OTP, há cache local em AsyncStorage, notificações via Expo Push e métricas do gestor. Os principais pontos fracos são a foto que não chega à API, o toque na notificação que não abre a demanda e o submódulo local fora do commit pinado.

Caminhos de arquivo desta avaliação são relativos a `grupos/g3/`. A avaliação do backend usa o commit pinado pelo superprojeto (`99001c1`), não o checkout local (`ee08cbd`), ver "Pontos de Melhoria".

## Membros

- RAPHAEL RENNAN SOARES DE MIRANDA
- RENÉ MELO DE LUCENA
- ALESSANDRA BARBOSA DE SANTANA
- MARIA GABRIELA DAMÁSIO BEZERRA
- ANA SOFIA DA SILVA MOURA
- CAMILA MARIA TEIXEIRA ALCÂNTARA
- SAMUEL SILVA ARAÚJO DE BRITO
- RAYANE CAVALCANTI DA SILVA
- LUCAS RODRIGUES DA SILVA JUNIOR
- VICTOR FERREIRA MARQUES

## Tabela de Avaliação (Total: 4,0 pontos)

| Item | Acompanhamento | Máx | Nota | Evidência / Observações |
| :---: | :--- | :---: | :---: | :--- |
| 1 | 06/11 | 0,25 | 0,25 | Estado global por Context API: `SessionProvider`/`useSession` em `mobile/src/contexts/session-context.tsx` e `DemandProvider`/`useDemands` em `mobile/src/contexts/demand-context.tsx`. A store de demandas é zerada quando o usuário muda. |
| 2 | 06/11 | 0,25 | 0,25 | `signIn`, `verifyMfa` e `signOut` em `session-context.tsx`; `register`, `login`, `verifyOtp` e `logout` em `mobile/src/services/auth-service.ts`. Perfis via `isGestor`/`isCidadao` em `mobile/src/models/usuario.ts`, usados em `views/demands-list-view.tsx`, `views/demand-detail-view.tsx` e `views/rights-portal-view.tsx`. O backend cria contas `Cidadao` no registro e `Gestor` pelo seed (`backend/prisma/seed.ts`). |
| 3 | 06/11 | 0,25 | 0,25 | Token e refresh token no SecureStore (`session-context.tsx`, `mobile/src/hooks/use-storage-state.ts`). `Authorization: Bearer` e rotação de refresh em `mobile/src/services/api-client.ts` (`request`, `rotateTokens`). Rotas privadas em `mobile/src/app/_layout.tsx` com `Stack.Protected guard={!!usuario}`. No backend, `authenticate` e `requireRole` em `demandRoutes.ts` e `metricsRoutes.ts`. |
| 4 | 06/11 | 0,25 | 0,25 | CRUD real: `mobile/src/services/demand-service.ts` chama `/demands` (GET, POST, PUT, PATCH `/status`, DELETE). Não há dados mockados no `mobile/src` (busca por mock/fake/dummy sem resultado). Persistência no Prisma/PostgreSQL (`backend/prisma/schema.prisma`). |
| 5 | 13/11 | 0,25 | 0,25 | Backend (commit `99001c1`): `demandService.ts` chama `notifyDemandCreated` e `notifyDemandStatusChange` (`updateStatus`), que gravam `notificacao` e enviam push via `https://exp.host/--/api/v2/push/send` em `backend/src/services/notificationService.ts`. App: registro do token em `mobile/src/services/notification-service.ts` (`registerPushToken`), chamado em `session-context.tsx`, e lista em `mobile/src/views/notifications-view.tsx`. Falta o toque na notificação abrir a demanda: `chamadoIdDaNotificacao` não é usado (ver melhorias). |
| 6 | 13/11 | 0,25 | 0,25 | Segurança: fluxo de MFA (`mobile/src/views/otp-verification-view.tsx`), tela de segurança e privacidade (`mobile/src/views/profile-security-view.tsx`) e `requireRole` no backend. Dados: `mobile/src/views/manager-metrics-view.tsx` mostra total de demandas, distribuição por categoria e tempo médio, a partir de `mobile/src/services/metrics-service.ts` e das rotas `/metrics/*` (`backend/src/routes/metricsRoutes.ts`). |
| 7 | 13/11 | 0,25 | 0,25 | Filtros de status, categoria, órgão e ordenação, enviados à API em `mobile/src/viewmodels/use-demands-list-view-model.ts` (`demandService.list`). A busca textual vai como `regiao` (endereço ou protocolo no backend), não há seletor estruturado de região. |
| 8 | 13/11 | 0,25 | 0,25 | `mobile/eas.json` (perfis development, preview com `buildType: apk` e production com autoIncrement). `mobile/app.config.ts` define `projectId`, `updates.url` e `runtimeVersion`. Há um APK no repositório raiz (`pi/APKs/G3_application-fiscalize-mobile.apk`). |
| 9 | 20/11 | 0,25 | 0,25 | `mobile/src/services/updates-service.ts` (`checkForRemoteUpdate`, `fetchUpdateAsync`, `reloadAsync`), chamado em `mobile/src/app/_layout.tsx`. Configuração em `mobile/app.config.ts` (`updates`, `runtimeVersion: appVersion`) e plugin `expo-updates`. Não há evidência de publicação de update via `eas update` (não verificável). |
| 10 | 20/11 | 0,25 | 0,25 | Cache de demandas por usuário em AsyncStorage (`fiscalize.demands.<id>`) em `mobile/src/contexts/demand-context.tsx`, com `readJson`/`writeJson` de `mobile/src/services/local-storage-service.ts`. A lista do filtro atual é mostrada antes da revalidação (`use-demands-list-view-model.ts`). A sessão fica no SecureStore, não no AsyncStorage (o enunciado cita AsyncStorage como exemplo). Ver a observação sobre o cache após logout. |
| 11 | 20/11 | 0,25 | 0,25 | Estados de loading (`isLoading`, `isRefreshing`, `isLoadingMore`), validação com `fieldErrors` em `mobile/src/viewmodels/use-demand-form-view-model.ts`, e `ApiError` com `isOffline`, timeout de 60 s e mensagens de erro em `mobile/src/services/api-client.ts`. |
| 12 | 20/11 | 0,25 | 0,125 | Organização em `models/`, `services/`, `viewmodels/`, `views/`, `contexts/`, com tipagem TypeScript. Perdeu pontos por resíduos do template Expo (`components/hint-row.tsx`, `components/external-link.tsx`, `components/ui/collapsible.tsx`, `scripts/reset-project.js`), por dois hooks de tema (`hooks/use-color-scheme.ts` e `hooks/use-theme.ts`) e pelo mesmo bloco de parâmetros de `demandService.list` duplicado no viewmodel de lista (`fetchPage` e o efeito de revalidação). |
| 13 | 27/11 | 0,25 | 0,25 | GlueStack UI como primitivos de `Button` e `Card` (`mobile/src/components/gluestack/button/index.tsx`, `gluestack/card/index.tsx`), encapsulados em `components/ui/button.tsx` e `components/ui/card.tsx`, usados em login, detalhe e lista. NativeWind configurado (`tailwind.config.ts`, `global.css`), mas com `className` em apenas 5 arquivos, então a estilização majoritária é `StyleSheet`. |
| 14 | 27/11 | 0,25 | 0,125 | Fluxo funcional: login (`login-view.tsx`), registro com GPS (`services/address-service.ts`, `getCurrentAddress`), filtros, atualização de status pelo gestor (`use-demand-detail-view-model.ts` e `demand-context.tsx`, `updateDemandStatus`) e notificação (backend). Perdeu metade do ponto porque a foto é capturada (`components/camera-capture.tsx`) e exibida, mas nunca enviada: `use-demand-form-view-model.ts` declara que `photoUri` fica "device-local" e `DemandInput` em `demand-service.ts` não tem campo de foto. O E2E Maestro (`automation/tests/e2e/fluxo/`) não cobre foto. |
| 15 | 27/11 | 0,25 | 0,25 | Evidência presente: `pi/APKs/G3_application-fiscalize-mobile.apk` (cerca de 140 MB), `mobile/eas.json` (perfil preview com APK). Não verificado se o APK instala e executa. O README não traz instruções de geração do APK nem de EAS build. Os arquivos foram criados em 01/12, após a data de 27/11 (observação, não descontada). |
| 16 | 27/11 | 0,25 | 0,25 | `README.md` com execução, `.env` (`EXPO_PUBLIC_API_BASE_URL`, `mobile/.env.example`) e link para o backend. `backend/README.md` (no commit pinado) cobre PostgreSQL, `DATABASE_URL`, migrações e seed. Documentação da API via Swagger em `GET /docs` (`backend/src/server.ts`, `backend/src/config/swagger.ts`). Screencast em link do Google Drive no README (acesso não verificado). |
| **TOTAL** | | **4,00** | **3,75** | |

## Pontos Positivos

- `mobile/src/contexts/session-context.tsx` e `mobile/src/services/api-client.ts`: sessão com token e refresh token no SecureStore, renovação com `refreshInFlight` para evitar corrida, logout que limpa tokens locais e distinção entre erro de rede (mantém a sessão) e sessão expirada (derruba a sessão).
- `mobile/src/contexts/demand-context.tsx`: store central de demandas, com cache por usuário e reset automático quando o usuário troca, além de atualização otimista de status e exclusão.
- `backend/src/services/demandService.ts` (commit `99001c1`): `updateStatus` grava a linha de timeline e dispara `notifyDemandStatusChange`, fechando o ciclo "registrar → acompanhar → notificar" no servidor.
- `backend/src/routes/metricsRoutes.ts` e `backend/src/routes/demandRoutes.ts`: `requireRole(['Gestor'])` nas métricas e na troca de status, e `requireRole(['Cidadao'])` na criação e edição, com a UI espelhando essas regras (`views/demand-detail-view.tsx`).
- `mobile/src/app/_layout.tsx` e `mobile/src/app/(app)/_layout.tsx`: `Stack.Protected` com guardas mutuamente exclusivas para `(app)` e `login`, e splash enquanto a sessão é restaurada.

## Pontos de Melhoria / Pendências

- **Foto não enviada à API (item 14).** `mobile/src/viewmodels/use-demand-form-view-model.ts` mantém `photoUri` só no aparelho, e `DemandInput` em `mobile/src/services/demand-service.ts` não tem campo de foto. O backend tem `fotourl` em `prisma/schema.prisma`, mas sem endpoint de upload. Falta upload (multipart ou URL) e persistência.
- **Toque na notificação não abre a demanda (item 5).** `chamadoIdDaNotificacao` em `mobile/src/services/notification-service.ts` é exportada e não é usada em nenhum lugar. Não há listener de `addNotificationResponseReceivedListener` nem tratamento de `useLastNotificationResponse`.
- **Submódulo local fora do commit pinado.** O superprojeto aponta `backend` para `99001c1`, mas o checkout em `grupos/g3/backend` está em `ee08cbd`, e `99001c1` não é ancestral dele. Nesse checkout não existem `notificationRoutes`, `/notifications`, `/dashboard/etl` nem o endpoint de push-token, então rodar o backend local a partir do checkout quebra as notificações do app. Recomenda-se `git submodule update` e confirmar a versão em produção no Render.
- **Cache de demandas sobrevive ao logout.** `signOut` em `session-context.tsx` não remove a chave `fiscalize.demands.<id>` do AsyncStorage, e o cache não é cifrado. Em aparelho compartilhado, os dados de um usuário continuam no disco. Sugestão: `remove` (de `local-storage-service.ts`) no logout.
- **Resíduos de template e duplicação (item 12).** Remover `components/hint-row.tsx`, `components/external-link.tsx`, `components/ui/collapsible.tsx` e `scripts/reset-project.js` se não forem usados. Unificar `hooks/use-color-scheme.ts` e `hooks/use-theme.ts`. Extrair os parâmetros de `demandService.list` para uma função única em `use-demands-list-view-model.ts`.
- **Filtro de região superficial.** A busca "Buscar por endereço..." envia `regiao` como texto livre (`use-demands-list-view-model.ts`), e o backend procura em `endereco` ou `protocolo`. Não há filtro estruturado por bairro, cidade ou região.
- **Segurança do seed.** O histórico registra um seed com credenciais conhecidas como "risco aceito" (commit de Samuel Araújo, em `docs/RNF-SEC`). Para a entrega final, o ideal é trocar as credenciais de demonstração ou documentá-las no README como ambiente de teste.
- **README incompleto para o build (item 15).** Falta o passo a passo para gerar o APK (`eas build --profile preview`), instalar e apontar o `EXPO_PUBLIC_API_BASE_URL` do build.
- **NativeWind subutilizado (item 13).** Há configuração, mas a maior parte da estilização segue em `StyleSheet`. Não é um bloqueio, mas o enunciado cita NativeWind e GlueStack como bibliotecas de refinamento.
- **Prazo.** Os APKs e os últimos commits são de 01/12, depois da data de 27/11 do acompanhamento final. Isso não foi descontado na nota, mas fica registrado.

## Itens não verificados

- **Publicação de OTA** (`expo-updates`): não há como confirmar, só a leitura do código, se há update publicado no canal `production`/`preview`.
- **Backend em produção**: o app aponta para `https://fiscalize-backend.onrender.com`. Não foi possível verificar se a versão em produção corresponde ao commit `99001c1`, nem o estado do banco.
- **Vídeo demonstrativo**: o link do Google Drive no README não foi aberto.
- **Testes E2E (Maestro)**: os arquivos YAML em `automation/tests/e2e/` foram lidos, mas não executados. Não se verificou a cobertura de GPS e câmera em dispositivo real.
