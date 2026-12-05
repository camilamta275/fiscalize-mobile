# Fiscalize Mobile — Sistema Integrado de Gestão Urbana de Pernambuco

## Criado por

- **Alessandra Barbosa**
- **Ana Sofia**
- **Camila Teixeira**
- **Lucas Rodrigues** 
- **Maria Gabriela**
- **René Lucena**
- **Raphael Miranda**
- **Rayane Cavalcanti**
- **Samuel Araujo**
- **Victor Ferreira**


## 🎯 Visão Geral

O **Fiscalize Mobile** é a aplicação móvel do Fiscalize, um sistema integrado de gestão urbana para registro, acompanhamento e análise de ocorrências em Pernambuco. O app já oferece fluxos de autenticação, registro e consulta de ocorrências, perfil, notificações e dashboard de dados; seu desenvolvimento continua em andamento.

Este repositório reúne o app mobile, o backend como submódulo Git, a automação de testes, a pipeline de dados e um servidor MCP de apoio. A versão web desenvolvida anteriormente pode ser consultada em **[Fiscalize Web](https://github.com/camilamta275/projeto-web)**.

### Screencast Fiscalize Mobile

Link Drive: https://drive.google.com/file/d/1A9lASBE0MWKhmuP7hNh5weCA5xh-lVMN/view?usp=drive_link

### APK Fiscalize Mobile

Link para instalar APK:
https://expo.dev/accounts/camilamta275/projects/mobile/builds/337cf9a4-201f-4a5c-ab2a-d2fd0864f447

## 📱 Objetivos da Versão Mobile

- Adaptar os principais fluxos do Fiscalize para uma experiência mobile.
- Facilitar o registro e o acompanhamento de ocorrências urbanas.
- Apoiar o trabalho de agentes de campo e fiscais diretamente no local da ocorrência.
- Aproveitar os recursos nativos dos dispositivos móveis, quando aplicável.
- Reutilizar o back-end e as regras de negócio já desenvolvidos na versão web.
- Melhorar a acessibilidade, a usabilidade e a agilidade no atendimento das demandas.

## ✨ Funcionalidades disponíveis

- Cadastro, login e verificação adicional por código para novos dispositivos.
- Criação, consulta, edição e acompanhamento de ocorrências, incluindo localização e foto.
- Perfil do usuário e configurações de segurança e notificações.
- Notificações no app e suporte a notificações push.
- Dashboard ETL mobile com indicadores de chamados, população e clima, abastecido pela pipeline de dados.
- Cache local das listas e detalhes consultados: sem conexão, é possível visualizar os dados em cache; criar, editar e alterar ocorrências exige conexão.

O envio de push remoto depende da configuração de credenciais e de um development build; o Expo Go no Android não oferece push remoto. Consulte o [guia do app mobile](./mobile/README.md) para detalhes de builds e notificações.

## 👥 Perfis de Usuário

- **Cidadão:** registra ocorrências e acompanha o andamento das demandas.
- **Atendente da Prefeitura:** cadastra demandas recebidas por outros canais e auxilia no atendimento.
- **Agente de Campo/Fiscal:** valida, complementa e atualiza as informações de uma ocorrência.
- **Gestor:** acompanha as demandas, distribui atividades e monitora os atendimentos.
- **Administrador:** gerencia usuários, órgãos, categorias e configurações do sistema.

## 📚 Stack Tecnológica

### Front-end Mobile

- **Framework Mobile:** Expo (React Native) com Expo Router
- **Linguagem:** TypeScript
- **Interface:** GlueStack UI (primitivos `Button` e `Card`) com NativeWind/Tailwind CSS para React Native, combinada com wrappers próprios reutilizáveis (`ThemedText`/`ThemedView`, `Button`, `Card`, `TextField` e cores em `src/constants/theme.ts`)
- **Navegação:** Expo Router (roteamento por arquivos, com `Stack.Protected` guardando as rotas autenticadas)
- **Gerenciamento de Estado:** Context API (`SessionProvider`, para a sessão do usuário) + estado local por tela, seguindo um padrão MVVM (`models/`, `services/`, `viewmodels/`, `views/`)
- **Formulários e Validação:** regras de formulário implementadas nos `viewmodels`; o código do frontend web fica no repositório separado do [Fiscalize Web](https://github.com/camilamta275/projeto-web)
- **Estilização responsiva:** NativeWind 4 + Tailwind CSS 3 e GlueStack UI para botões e cartões, mantendo os wrappers do app e os tokens visuais em `src/constants/theme.ts`
- **Recursos nativos e armazenamento:** `expo-secure-store` (sessão), AsyncStorage (cache), `expo-location` (GPS), `expo-camera` (foto) e `expo-notifications` (notificações)
- **Testes:** não há suíte unitária configurada em `mobile/package.json`; os fluxos E2E mobile ficam em `automation/tests/e2e/` e usam Maestro

### Back-end

O backend vive em um repositório próprio e está incluído aqui como submódulo Git em `backend/` — veja [Integração com o Back-end](#-integração-com-o-back-end).

- **API/Servidor:** Express 5 sobre Node.js 22.14.0 — [fiscalize-backend](https://github.com/rapheto/fiscalize-backend)
- **Linguagem:** TypeScript
- **Banco de Dados:** PostgreSQL 14+ com Prisma ORM 7
- **Integração:** API REST consumida pela aplicação mobile, documentada via Swagger em `GET /docs`

### Dados e ferramentas de apoio

- **Pipeline ETL (`etl/`):** integra chamados do backend com dados de clima da Open-Meteo e população do IBGE; transforma e carrega as camadas Bronze, Silver e Gold usando MongoDB, Spark, SQLite e Neon PostgreSQL. O dashboard mobile consome dados Gold pelo backend. Veja o [guia do ETL](./etl/README-ETL.md).
- **Servidor MCP (`mcp/`):** ferramenta auxiliar baseada em FastMCP para consultas ao Neon com um provedor compatível com a API OpenAI. Veja o [README do MCP](./mcp/README.md).

## 🏗️ Arquitetura do Projeto

```text
fiscalize-mobile/
├── .github/                # Workflows e automações de CI
├── automation/             # Testes de API e E2E (Pytest + Maestro)
├── backend/                # Submódulo Git → fiscalize-backend (API REST)
├── docs/                   # Documentação do projeto
├── etl/                    # Pipeline de dados e dashboard Streamlit
├── mcp/                    # Servidor MCP auxiliar
└── mobile/                 # App Expo (React Native)
    ├── app.config.ts       # Configuração Expo
    ├── .env.example        # EXPO_PUBLIC_API_BASE_URL
    └── src/                # Rotas, componentes, serviços e telas do app
```

## 🚀 Como Executar o Projeto

**Funciona em Windows, macOS e Linux** — Node.js, o Expo CLI e o Metro (o bundler) são multiplataforma. A única coisa que só existe no macOS é o **simulador de iOS** (exige Xcode); em Windows/Linux você testa em um **celular físico** (Android ou iPhone, não importa o sistema do seu computador) usando o app Expo Go, ou em um emulador Android (exige Android Studio, mas **não é obrigatório** — dá pra desenvolver 100% num celular físico).

### Pré-requisitos

- **Node.js 20+** para o app mobile; use **Node.js 22.14.0** ao executar o backend localmente
- **App Expo Go** instalado no celular — [Android](https://play.google.com/store/apps/details?id=host.exp.exponent) ou [iOS](https://apps.apple.com/app/expo-go/id982107779)
  - No **iOS físico**, o Expo Go exige estar logado com a mesma conta Expo do computador (`npx expo login`) — é gratuito, só criar conta em [expo.dev](https://expo.dev). No Android não precisa.
- **PostgreSQL** — só se for rodar o backend localmente (veja o [README do backend](./backend/README.md))
- Android Studio ou Xcode — **opcionais**, só se você quiser usar um emulador/simulador em vez de celular físico

### Instalação

1. Clone este repositório junto com o submódulo do back-end:

```bash
git clone --recurse-submodules https://github.com/camilamta275/fiscalize-mobile.git
cd fiscalize-mobile
```

> Já clonou sem o `--recurse-submodules`? Rode `git submodule update --init`.

2. Instale as dependências do app mobile:

```bash
cd mobile
npm install
```

3. Configure a URL da API:

```bash
cp .env.example .env
```

O padrão já aponta para o backend publicado em `https://fiscalize-backend.onrender.com`, então funciona no emulador, no simulador e em celular físico sem precisar do backend local.

Para testar contra a API local (passo 4 abaixo), ajuste `EXPO_PUBLIC_API_BASE_URL` no `.env`:
   - Emulador Android → `http://10.0.2.2:3000`
   - Simulador iOS → `http://localhost:3000`
   - **Celular físico** → o IP da sua máquina na rede local, ex: `http://192.168.0.10:3000`. Descubra o seu com `ipconfig getifaddr en0` (macOS) ou `ipconfig` (Windows, procure por "Endereço IPv4"). Esse IP muda se você trocar de Wi-Fi — é só atualizar o `.env` de novo quando isso acontecer.

> No plano gratuito do Render a API hiberna sem uso e a primeira requisição pode demorar até ~1 minuto para responder.

4. Suba o backend (em outro terminal — veja o [README do backend](./backend/README.md) para configurar banco de dados e seed):

```bash
cd backend
npm ci
cp .env.example .env    # preencha DATABASE_URL e JWT_SECRET
npm run dev             # sobe em http://localhost:3000
```

5. Rode o app mobile:

```bash
cd mobile
npx expo start
```

No terminal vai aparecer um QR code — escaneie com a **Câmera** do iPhone (abre direto no Expo Go) ou pelo próprio app **Expo Go** no Android. Se preferir um emulador/simulador, pressione `a` (Android) ou `i` (iOS, só no Mac) no terminal onde o `expo start` está rodando.

> Se o celular não conseguir conectar (erro de rede), confira se ele está na **mesma rede Wi-Fi** do computador e se o `.env` tem o IP certo. Como alternativa, `npx expo start --tunnel` cria um túnel público que funciona mesmo em redes diferentes (mais lento, mas contorna problemas de firewall/rede corporativa).

## 🔗 Integração com o Back-end

O back-end fica em um repositório próprio, [fiscalize-backend](https://github.com/rapheto/fiscalize-backend), incluído aqui como **submódulo Git** na pasta `backend/`. Assim o código da API fica disponível para o desenvolvimento local sem duplicar o histórico neste repositório.

### Obter e atualizar o submódulo

```bash
git submodule update --init      # primeira vez, após clonar
git submodule update --remote    # trazer a versão mais recente do back-end
```

O submódulo aponta para um commit fixo. Ao atualizá-lo, comite a mudança para que todo o time use a mesma versão:

```bash
git add backend && git commit -m "chore: atualiza submódulo do back-end"
```

### Rodar a API localmente

```bash
cd backend
npm ci
cp .env.example .env    # preencha DATABASE_URL e JWT_SECRET
npm run dev             # sobe em http://localhost:3000
```

As instruções completas (banco de dados, migrações e seed) estão no [README do back-end](./backend/README.md).

### Configurar o endereço da API

O app mobile aponta para o backend publicado em `https://fiscalize-backend.onrender.com` por padrão (definido em `mobile/src/services/api-client.ts`). Para usar a API local, defina `EXPO_PUBLIC_API_BASE_URL` — veja o passo 3 de [Como Executar o Projeto](#-como-executar-o-projeto).

> Nunca adicione senhas, tokens ou outras credenciais diretamente ao repositório.

## 🧪 Testes

- **Backend:** testes automatizados com Jest (`cd backend && npm test`).
- **API:** testes de integração em `automation/tests/api/`, executados com Pytest.
- **Mobile E2E:** fluxos Maestro e testes de integração em `automation/tests/e2e/`; consulte o [guia de automação](./automation/README.md) para preparar o ambiente e executar.
- **App mobile:** não há script `test` nem suíte unitária configurada em `mobile/package.json`; `cd mobile && npm run lint` executa o ESLint.

## 🗺️ Status do Projeto

🚧 **Em desenvolvimento contínuo** — o app já inclui autenticação, registro e acompanhamento de ocorrências, perfil, notificações e dashboard ETL. Consulte os guias de cada módulo para instruções e limitações específicas.

## 📌 Versão Web

A primeira etapa do Fiscalize foi desenvolvida como uma aplicação web. O repositório original contém o histórico e a implementação da versão anterior:

➡️ **[Acessar o repositório do Fiscalize Web](https://github.com/camilamta275/projeto-web)**

## Uso de IA

As atividades que utilizam ferramentas de IA são registradas individualmente nos arquivos de [USO_IA](./USO_IA), com a ferramenta utilizada, a contribuição realizada e a confirmação de revisão humana.

## 📄 Licença

MIT

