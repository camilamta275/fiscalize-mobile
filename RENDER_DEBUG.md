# Diagnóstico do backend no Render

Comandos para descobrir por que o backend (`fiscalize-backend.onrender.com`) não responde.

> **Atenção:** rode tudo no **Terminal.app**, fora do Claude Code (o sandbox dele bloqueia `dig`, `curl` e o domínio do Render).
> **Nunca** escreva a chave neste arquivo, no chat nem em commits. Ela é a chave do admin: use só para consultar (leitura).

## 0. Erro observado

No emulador Android, o login mostra:

```
Falha de rede (Error: fetch failed: java.net.UnknownHostException:
Unable to resolve host "fiscalize-backend.onrender.com")
```

`UnknownHostException` significa que o nome do host não resolve (DNS). Pode ser URL errada, serviço apagado ou DNS do emulador. Não é um erro de código do backend.

## 1. Guardar a chave na sessão (não aparece na tela)

```bash
read -s RENDER_API_KEY && export RENDER_API_KEY
```

Cole a chave do admin (Cmd+V), nada aparece, aperte Enter. Conferir sem mostrar:

```bash
echo ${#RENDER_API_KEY}
```

Se der um número maior que 0, está certo. Vale só para essa janela do terminal.

### 1.1 Conferir qual chave está em uso

Se o `echo` acima deu um número sem você ter colado nada, a variável já vem do seu ambiente (geralmente do `~/.zshrc`) e pode ser outra chave, não a do admin.

Ver em quais arquivos ela é definida (só lista os nomes dos arquivos, sem mostrar a chave):

```bash
grep -l RENDER_API_KEY ~/.zshrc ~/.zprofile ~/.zshenv ~/.bashrc 2>/dev/null
```

Ver a linha onde ela é definida (**mostra a chave inteira**, não cole a saída no chat):

```bash
grep -n RENDER_API_KEY ~/.zshrc
```

Ver só o início e o fim da chave em uso, para comparar com a do admin (chaves da Render costumam começar com `rnd_`):

```bash
echo "${RENDER_API_KEY:0:4}...${RENDER_API_KEY: -4}"
```

Ver de quem é a chave, perguntando à Render (não mostra a chave):

```bash
curl -sS -H "Authorization: Bearer $RENDER_API_KEY" https://api.render.com/v1/owners \
  | python3 -c 'import sys,json; [print(o["owner"]["id"], o["owner"]["name"], o["owner"]["email"]) for o in json.load(sys.stdin)]'
```

Se mostrar o workspace do Fiscalize, é a chave certa. Se mostrar outro workspace ou der `unauthorized`, é outra chave.

Para usar a chave do admin só nesta sessão, sem mexer no `~/.zshrc`:

```bash
unset RENDER_API_KEY
echo ${#RENDER_API_KEY}   # deve mostrar 0
read -s RENDER_API_KEY && export RENDER_API_KEY
echo ${#RENDER_API_KEY}   # deve mostrar um número maior que 0
```

Se preferir trocar de vez, edite a linha `export RENDER_API_KEY=...` no `~/.zshrc`. Se o valor antigo for seu e usado em outro lugar, comente a linha com `#` em vez de apagar.

## 2. O host resolve no seu Mac?

```bash
dig +short fiscalize-backend.onrender.com
curl -sS -o /dev/null -w "HTTP %{http_code}\n" -m 15 https://fiscalize-backend.onrender.com/
```

- Sem resposta no `dig` e "Could not resolve host" no `curl`: URL errada ou serviço apagado. Vá para o passo 3.
- Respondeu (IP e código HTTP): o backend existe. Se o emulador falha, o problema é o DNS dele (passo 6).

## 3. Listar os serviços e ver a URL real

```bash
curl -sS -H "Authorization: Bearer $RENDER_API_KEY" \
  "https://api.render.com/v1/services?limit=20" \
  | python3 -c 'import sys,json; [print(s["service"]["id"], s["service"]["name"], "suspended="+s["service"]["suspended"], s["service"].get("serviceDetails",{}).get("url")) for s in json.load(sys.stdin)]'
```

Anote o `id` (começa com `srv-`) e a URL.

- URL diferente de `fiscalize-backend.onrender.com` (ex.: `fiscalize-backend-x1y2.onrender.com`): corrija a URL no app mobile.
- `suspended=suspended`: serviço suspenso, reative no dashboard.
- Serviço não aparece: foi apagado ou está em outro workspace.

Se a resposta for um erro de autenticação (`unauthorized`), a chave está errada ou foi revogada.

## 4. Últimos deploys (troque `srv-XXXX`)

```bash
curl -sS -H "Authorization: Bearer $RENDER_API_KEY" \
  "https://api.render.com/v1/services/srv-XXXX/deploys?limit=5" \
  | python3 -c 'import sys,json; [print(d["deploy"]["id"], d["deploy"]["status"], d["deploy"]["createdAt"]) for d in json.load(sys.stdin)]'
```

Procure por `build_failed`, `update_failed` ou `deactivated`. O último deve estar `live`.

## 5. Logs do serviço

Pegue o `OWNER_ID` (começa com `tea-` ou `usr-`):

```bash
curl -sS -H "Authorization: Bearer $RENDER_API_KEY" https://api.render.com/v1/owners
```

Depois os logs (troque `OWNER_ID` e `srv-XXXX`):

```bash
curl -sS -H "Authorization: Bearer $RENDER_API_KEY" \
  "https://api.render.com/v1/logs?ownerId=OWNER_ID&resource=srv-XXXX&limit=50&direction=backward"
```

Confirme também que a API responde (use a URL do passo 3):

```bash
curl -sS -o /dev/null -w "HTTP %{http_code}\n" https://URL-DO-PASSO-3/
```

502/503 depois de um tempo parado é normal no plano gratuito: o serviço dorme e leva cerca de 50 segundos para acordar.

## 6. Se o host resolve no Mac mas não no emulador

Onde o app define a URL da API:

```bash
grep -rn "onrender.com" mobile --include=*.ts --include=*.tsx --include=*.js --include=*.json -l --exclude-dir=node_modules
```

Teste o DNS do emulador:

```bash
adb shell ping -c 1 8.8.8.8
adb shell ping -c 1 fiscalize-backend.onrender.com
```

- O primeiro funciona e o segundo não: reinicie o emulador com DNS próprio:
  `emulator -avd Medium_Phone -dns-server 8.8.8.8 -no-snapshot-load`
- Os dois falham: o emulador está sem internet (VPN ativa é causa comum).

## 7. Limpar depois de usar

```bash
unset RENDER_API_KEY
```
