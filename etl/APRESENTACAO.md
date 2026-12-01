# Fiscalize — Produto baseado em dados

> Chamados urbanos do Recife enriquecidos com **clima** (Open-Meteo) e **população** (IBGE), tratados por uma pipeline Bronze → Silver → Gold e entregues em dashboards web e mobile.

---

## 1. O produto

| | |
|---|---|
| **Produto** | **Dashboard ETL** no Fiscalize mobile |
| **Pergunta que responde** | Quais bairros concentram mais chamados *por habitante*? Chuva e calor influenciam os chamados? |
| **Fonte do produto** | Banco montado pela pipeline (Neon). **Nunca a API direto.** |

---

## 2. Arquitetura

O pipeline executa, nesta ordem:

1. **Bronze:** sincroniza os chamados do backend e lê `chamados_raw`, garantindo as cargas brutas de clima (`clima_raw`) e população (`populacao_ibge_raw`) no MongoDB.
2. **Silver:** monta `silver_chamado`, `silver_clima_diario` e `silver_bairro_populacao` com Apache Spark.
3. **Gold:** gera `chamados_clima`, `chamados_populacao` e `chamados_clima_diario` exclusivamente a partir das tabelas silver, também com Apache Spark.
4. **Load:** grava silver e gold no SQLite local e no Neon.

```mermaid
flowchart TD
    subgraph FONTES["FONTES"]
        direction LR
        A1["Open-Meteo<br/>API de clima"]
        A2["IBGE Censo 2022<br/>API de população"]
        A3["PostgreSQL do backend<br/>chamados do app"]
    end

    subgraph BRONZE["🥉 BRONZE · MongoDB Atlas · dado bruto"]
        direction LR
        B1["clima_raw"]
        B2["populacao_ibge_raw"]
        B3["chamados_raw"]
    end

    SPARK{{"⚡ Apache Spark<br/>limpeza · normalização · agregação"}}

    subgraph SILVER["🥈 SILVER · Neon · dado tratado"]
        direction LR
        S1["silver_clima_diario"]
        S2["silver_bairro_populacao"]
        S3["silver_chamado"]
    end

    subgraph GOLD["🥇 GOLD · Neon · dado agregado"]
        direction LR
        G1["chamados_clima_diario"]
        G2["chamados_populacao"]
    end

    subgraph PROD["PRODUTO"]
        direction LR
        P1["Dashboard Streamlit"]
        P2["Backend /dashboard/population"]
        P3["App mobile"]
    end

    A1 --> B1
    A2 --> B2
    A3 --> B3
    BRONZE --> SPARK --> SILVER --> GOLD
    G1 --> P1
    G1 --> P2
    G2 --> P1
    G2 --> P2 --> P3

    CF(["Credenciais · .env + config.py"]) -.-> FONTES
```

---

## 3. Fluxo do dado — do início ao dashboard

```mermaid
flowchart TD
    A["Cidadão registra chamado no app"] --> B[("PostgreSQL do backend")]
    B -->|"1 · Sync<br/>upsert por id"| C[("BRONZE · MongoDB<br/>chamados_raw")]
    D["Open-Meteo<br/>só busca se faltar intervalo"] -->|"2 · Extract"| E[("BRONZE · MongoDB<br/>clima_raw")]
    F["IBGE Censo 2022<br/>só baixa se coleção vazia"] -->|"2 · Extract"| G[("BRONZE · MongoDB<br/>populacao_ibge_raw")]

    C & E & G -->|"lê a carga mais recente<br/>(data_extracao)"| H{{"3 · Spark LIMPA<br/>bairro sem acento · data local de Recife · nulos tratados"}}
    H -->|"grava<br/>DELETE + INSERT"| I[("SILVER · Neon (PostgreSQL)<br/>silver_chamado<br/>silver_clima_diario<br/>silver_bairro_populacao")]

    I -->|"lê só a silver"| J{{"4 · Spark AGREGA<br/>chamados ÷ população × 1.000<br/>chamados × clima por dia"}}
    J -->|"grava<br/>DELETE + INSERT"| K[("GOLD · Neon (PostgreSQL)<br/>chamados_populacao<br/>chamados_clima_diario<br/>chamados_clima")]

    K -->|"5 · lê"| L["Dashboard Streamlit"]
    K -->|"5 · lê"| M["Backend → App mobile"]

    classDef tabela fill:#e8f1ff,stroke:#2f6fd6,color:#000
    classDef spark fill:#fff3d6,stroke:#e08a00,color:#000
    class B,C,E,G,I,K tabela
    class H,J spark
```

**Como ler:** cilindros azuis são **tabelas guardadas** (onde o dado fica). Hexágonos laranja são o **Spark trabalhando** (lê uma camada, transforma, grava a próxima). **Neon** é o PostgreSQL na nuvem que guarda silver e gold. O texto nas setas diz o que passa ou como é gravado. A gold lê **só a silver**, nunca o bronze direto. No `run_etl.py`, silver e gold também são gravadas no SQLite local.

### O que acontece em cada etapa

| # | Etapa | Entrada | Saída | Tratamento-chave |
|---|---|---|---|---|
| 1 | **Sync** | PostgreSQL do backend | `chamados_raw` | Upsert por `id`; coordenada `(0,0)` vira "sem coordenada" |
| 2 | **Extract** | Open-Meteo / IBGE | `clima_raw` / `populacao_ibge_raw` | Carimbo `data_extracao`; chama a API só quando necessário |
| 3 | **Silver** (Spark) | Bronze | `silver_*` | Bairro em maiúsculas, sem acento, espaços colapsados; `-`, `N/A`, `...` → nulo; chuva `0` preservada |
| 4 | **Gold** (Spark) | Silver | `chamados_*` | `chamados_por_1000`; cruzamento por data local de Recife; sem bairro → `NAO INFORMADO` |
| 5 | **Consumo** | Gold (Neon) | Dashboards | Lê somente o banco |

---

## 4. Idempotência — rodar de novo não duplica

| Camada | Mecanismo |
|---|---|
| Sync de chamados | `_id` = id do chamado → **upsert** |
| Bronze (APIs) | ID determinístico por snapshot + manifesto `_etl_raw_loads`. Mesmo conteúdo = nenhum documento novo; conteúdo diferente = novo snapshot (histórico preservado) |
| Silver / Gold no Neon | `DELETE` + `INSERT` **na mesma transação** (sem `DROP`/`TRUNCATE`) |

---

## 5. Orquestração — Prefect

```mermaid
flowchart LR
    T1[Sincronizar<br/>chamados] --> T2[Ler chamados<br/>+ intervalo de datas]
    T2 --> T3[Garantir clima]
    T2 --> T4[Garantir população]
    T3 & T4 --> T5[Extrair do<br/>MongoDB]
    T5 --> T6[Silver<br/>Spark]
    T6 --> T7[Carregar silver<br/>SQLite + Neon]
    T7 --> T8[Gold<br/>Spark]
    T8 --> T9[Carregar gold<br/>SQLite + Neon]
```

- **Agendamento:** `serve_etl.py` → cron `0 3 * * *`, fuso `America/Recife`
- **Execução manual:** `python flow_etl.py`
- **Execução sem Spark/Prefect:** `python run_etl.py` (mesma lógica em Pandas)

### Fluxo do `run_etl.py`

Função `run_etl()`: executa o medallion completo em um único processo. O sync dos chamados é uma etapa separada (`python -m src.sync_chamados`).

```mermaid
flowchart TD
    START(["run_etl()"]) --> INIT["Instancia Extract · Transform · Load · Seed_Mongo"]
    INIT --> E1["Etapa 1 · busca_chamados<br/>lê chamados_raw (MongoDB)"]
    E1 --> INT["intervalo_chamados<br/>data_inicio → data_fim"]

    INT --> GC["garantir_clima"]
    GC --> GC1{"clima_raw cobre<br/>o intervalo?"}
    GC1 -->|"não, vazio ou<br/>carregar_clima_da_api"| GC2["Seed_Mongo: busca Open-Meteo<br/>e salva em clima_raw"]
    GC1 -->|sim| GC3["usa clima_raw existente"]

    INT --> GP["garantir_populacao"]
    GP --> GP1{"populacao_ibge_raw<br/>vazia?"}
    GP1 -->|"sim ou<br/>carregar_populacao_da_api"| GP2["Seed_Mongo: baixa IBGE<br/>e salva em populacao_ibge_raw"]
    GP1 -->|não| GP3["usa populacao_ibge_raw existente"]

    GC2 & GC3 & GP2 & GP3 --> E2["Etapa 2 · Silver (Transform)<br/>silver_chamado · silver_clima_diario · silver_bairro_populacao"]
    E2 --> L1["carregar_tabelas<br/>SQLite + Neon"]
    L1 --> E3["Etapa 3 · Gold (Transform, a partir da silver)<br/>chamados_clima · chamados_populacao · chamados_clima_diario"]
    E3 --> L2["carregar_tabelas<br/>SQLite + Neon"]
    L2 --> END(["finally: ext.close() · ld.close()"])
```

| Etapa | Função | O que faz |
|---|---|---|
| 1 | `busca_chamados` · `intervalo_chamados` | Lê o bronze e define o intervalo de datas necessário para o clima |
| 1 | `garantir_clima` · `garantir_populacao` | Só chama Open-Meteo / IBGE se faltar cobertura (ou se forçado por parâmetro) |
| 2 | `build_silver_*` + `carregar_tabelas` | Trata o bronze e grava silver no SQLite e no Neon |
| 3 | `build_gold_*` + `carregar_tabelas` | Gera gold só a partir da silver e grava no SQLite e no Neon |

Variante `run_populacao()`: lê os chamados, garante a população, reconstrói `silver_chamado` e `silver_bairro_populacao` e regrava apenas `chamados_populacao`. Não consulta o clima.

---

## 6. Como rodar e atualizar o dashboard no app

### Rodar a pipeline completa (ordem recomendada)

```bash
cd etl
python -m src.sync_chamados   # backend → MongoDB (chamados_raw)
python flow_etl.py            # bronze → silver → gold → Neon
```

### Agendado (Prefect, diário às 03:00)

```bash
python -m prefect server start   # terminal 1
python serve_etl.py              # terminal 2 (manter ativo)
```

### Atualização rápida: só chamados novos no app

```bash
cd etl
python -m src.sync_chamados
python -c "from run_etl import run_populacao; run_populacao()"
```

Depois, no app: **puxe a tela do Dashboard ETL para baixo** ou toque no ícone de refresh.

> ⚠️ Rodar **só** o `sync_chamados` **não** muda o app. O dashboard lê `chamados_populacao` no Neon, que só é regravada pelo ETL.

| Quero atualizar | Comando |
|---|---|
| Chamados no app (rápido) | `sync_chamados` + `run_populacao()` |
| Chamados + clima (completo) | `sync_chamados` + `flow_etl.py` |
| Dashboard web | `python -m streamlit run dashboard/app.py` |

---

## 7. Resultado — Dashboard ETL no app

Tela **Dashboard ETL** do app mobile, lendo as tabelas gold do Neon via backend.

<table>
<tr>
<td align="center"><b>1 · Localização</b></td>
<td align="center"><b>2 · Chamados × população</b></td>
<td align="center"><b>3 · Clima × chamados</b></td>
<td align="center"><b>4 · Dia a dia e bairros</b></td>
</tr>
<tr>
<td><img src="../docs/evidencias-etl-prefect/app_dashboard_etl_perfil.png" width="260"></td>
<td><img src="../docs/evidencias-etl-prefect/app_dashboard_etl_visao_geral.png" width="260"></td>
<td><img src="../docs/evidencias-etl-prefect/app_dashboard_etl_clima.png" width="260"></td>
<td><img src="../docs/evidencias-etl-prefect/app_dashboard_etl_detalhes.png" width="260"></td>
</tr>
</table>

| Tela | O que mostra | Gold de origem |
|---|---|---|
| 1 | KPIs (32 chamados · 259.460 hab. · 0,08 por 1.000 hab.), filtro por bairro, ranking, alerta de qualidade (25% sem bairro) | `chamados_populacao` |
| 2 | Chuva acumulada, temperatura média, pico de chamados, correlação chuva × chamados (r = 0,13), gráfico diário | `chamados_clima_diario` |
| 3 | Tabela dia a dia (chamados · °C · mm) e detalhamento por bairro | `chamados_clima_diario` · `chamados_populacao` |

> O dado do app (Open-Meteo + IBGE + chamados) chega via pipeline. O app só lê o Neon.

---

## 8. Stack

| Camada | Tecnologia |
|---|---|
| Fontes | Open-Meteo · IBGE Censo 2022 · PostgreSQL (backend) |
| Bronze | MongoDB Atlas |
| Transformação | Apache Spark 4.0.1 (Java 17/21) |
| Silver / Gold | Neon (PostgreSQL) + SQLite local |
| Orquestração | Prefect |
| Produto | Streamlit · App mobile (via backend) |

---

## 9. Checklist de requisitos

| Requisito | Status | Como |
|---|:-:|---|
| Dados vêm de **APIs públicas** | ✅ | Open-Meteo (clima) e IBGE (população) |
| Passam pela **pipeline do grupo** | ✅ | `flow_etl.py` |
| Produto lê do **banco**, não da API | ✅ | Streamlit e backend consultam as tabelas gold no Neon |
| Web **ou** mobile | ✅ | Os dois: Streamlit + app mobile |
| **Bronze** (bruto no MongoDB) | ✅ | `chamados_raw`, `clima_raw`, `populacao_ibge_raw` |
| **Silver** (tratado no Neon) | ✅ | `silver_chamado`, `silver_clima_diario`, `silver_bairro_populacao` |
| **Gold** (agregado para o produto) | ✅ | `chamados_populacao`, `chamados_clima_diario`, `chamados_clima` |
| **Cargas idempotentes** | ✅ | Ver seção 5 |
| **Transformação com Spark** | ✅ | `src/spark_transform.py` |
| **Orquestração com Prefect** | ✅ | Flow + deployment agendado |
| **Credenciais fora do código** | ✅ | `.env` (não versionado) + `src/config.py` |

---

## 10. Limitações conhecidas

- O sync não remove chamados apagados no backend (soft-delete continua no bronze, na silver e no dashboard).
- Rodar só o sync **não** atualiza o dashboard. É preciso rodar a pipeline (ou a etapa de população).
- Clima de datas muito recentes pode ficar nulo até a Open-Meteo publicar o histórico.

---