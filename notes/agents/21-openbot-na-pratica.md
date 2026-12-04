# OpenBot na Prática: um time de agentes no seu próprio servidor

## O problema do assistente que só conversa

Um chat de IA comum resolve bem uma pergunta isolada, mas tropeça em três coisas que importam no dia a dia. Ele **esquece**: a conversa de ontem não existe hoje, a menos que você cole o contexto de novo. Ele **não age**: sabe explicar como conferir a fatura do cartão, mas não abre o extrato. E ele **só trabalha quando você está olhando**: não roda às 5h da manhã para lançar os gastos de ontem numa planilha.

Agentes persistentes atacam esses três pontos ao mesmo tempo. Em vez de uma conversa descartável, você tem um "colega" com nome, instruções, [memória](/labs/ai/agents/04-memoria/), [ferramentas](/labs/ai/agents/03-ferramentas/) e uma agenda própria. O **OpenBot** é uma das formas de montar isso, com uma escolha que muda bastante coisa: ele roda no **seu** computador, usando os modelos que **você** já assina.

Esta nota explica o que é o OpenBot, os conceitos por trás dele, como ele se compara ao Grok Bot, o que as pessoas vêm fazendo com esse tipo de agente e, no fim, o passo a passo de um setup real: um notebook com Linux Mint, tudo em Docker, Gmail, finanças, Home Assistant, Alexa e WhatsApp, com um gateway de segurança no meio.

## O que é o OpenBot

O OpenBot é um app *local-first* para criar e operar agentes de IA persistentes. Existe como app desktop (macOS, Windows, Linux), como servidor em Docker e como app de iOS que se conecta ao servidor. O código está no GitHub (`nightly-labs/openbot`) sob a licença PolyForm Noncommercial: uso pessoal e não comercial é livre; uso no trabalho pede licença paga.

Cada agente ganha uma pasta de trabalho própria, uma conversa contínua, memória, [skills](/labs/ai/agents/09-agent-skills/) e rotinas. A peça mais interessante é que o OpenBot **não tem um modelo próprio**. Ele orquestra os agentes de linha de comando que você já usa, como Claude Code, Codex, Gemini CLI ou Grok CLI, e cada um entra com o seu próprio login. O histórico fica separado do modelo, então dá para trocar de modelo sem perder a conversa.

> **Atenção:** por padrão, os agentes rodam com acesso total ao ambiente (`danger-full-access`, sem confirmar cada ação). A própria documentação do projeto diz que o OpenBot não é uma sandbox. Isso é uma decisão de produto, e é o motivo de quase toda a arquitetura da segunda metade desta nota existir.

## Os conceitos por trás

Vale separar as camadas, porque elas se confundem fácil. Um agente útil é a soma de seis peças, e o OpenBot cuida de quase todas, exceto do modelo:

- **Modelo:** a rede neural que gera texto e decide qual ferramenta chamar (Claude, GPT, Gemini, Grok). É o "cérebro" alugado.
- **Harness:** o programa que roda o loop do agente em volta do modelo, como o Claude Code e o Codex. Executa comandos, lê arquivos e chama ferramentas. A diferença entre harness e framework aparece em [Framework ou Harness?](/labs/ai/agents/19-framework-ou-harness/).
- **Ferramentas via MCP:** o que o agente consegue tocar no mundo. O [MCP](/labs/ai/agents/06-mcp/) padroniza como um servidor expõe ferramentas para qualquer harness.
- **Memória:** fatos que sobrevivem entre conversas. O agente salva e busca, e uma revisão automática roda depois de algumas trocas.
- **Skills:** procedimentos salvos e reaproveitáveis, como "fechar o mês" ou "conferir a fatura". O agente pode criar e revisar as próprias.
- **Rotinas e canais:** quando e por onde o agente trabalha (agenda, webhook, app, Slack, Discord, Telegram, WhatsApp).

```mermaid
flowchart LR
    subgraph Entradas
        A[App desktop ou iOS]
        B[WhatsApp, Telegram, Slack, Discord]
        C[Rotina por horário ou webhook]
    end
    subgraph OpenBot["OpenBot (sua máquina)"]
        D[Agente: instruções, memória e skills]
        E[Harness: Claude Code, Codex, Gemini]
    end
    A --> D
    B --> D
    C --> D
    D --> E
    E -- prompt --> F[(Provedor do modelo na nuvem)]
    E -- chamadas --> G[Ferramentas: MCP, shell, navegador]
```

Repare que o modelo fica do lado de fora: o OpenBot fala com o harness, e o harness fala com o provedor. Tudo o que o agente lê, inclusive o resultado das ferramentas, vai para esse provedor.

### Traga seu próprio agente

Como o OpenBot reaproveita os CLIs, a conta é a que você já tem. Se você assina o Claude, o agente usa o Claude Code logado na sua assinatura; se assina o ChatGPT, usa o Codex. O OpenBot não copia essas credenciais, só chama o binário. Também dá para usar provedores por chave de API (OpenRouter, DeepSeek), endpoints compatíveis com OpenAI e modelos locais no Ollama ou no LM Studio. Na prática, você escolhe o modelo por agente: o que lida com finanças usa o mais forte, o que só resume notícias pode usar algo mais barato.

### Rotinas: o agente trabalhando sem você

Uma rotina liga um agente a um gatilho. O gatilho pode ser **horário** ("todo dia às 5h") ou **webhook**: uma URL que recebe um `POST` assinado com HMAC-SHA256. O OpenBot confere a assinatura, rejeita eventos com mais de 5 minutos e ignora entregas repetidas pelo mesmo ID. Qualquer serviço que fale o padrão Standard Webhooks consegue disparar um agente, e é assim que a Alexa conversa com ele no setup descrito mais abaixo.

## O que ele consegue usar

| Categoria         | Opções                                                                       | Como conecta                               |
| ----------------- | ---------------------------------------------------------------------------- | ------------------------------------------ |
| Modelos via CLI   | Claude Code, Codex, Gemini, Grok, Cursor, Cline, Copilot, Mistral Vibe, Kimi | Login do próprio CLI ou variável de chave  |
| Modelos por chave | OpenRouter, DeepSeek, endpoints compatíveis com OpenAI                       | Chave de API, guardada criptografada       |
| Modelos locais    | Ollama, LM Studio                                                            | Detectados automaticamente                 |
| Canais            | Slack, Discord, Telegram, WhatsApp                                           | Marketplace, em Apps                       |
| Ferramentas       | Qualquer servidor MCP, terminal, arquivos, navegador embutido, Computer Use  | Configuração de MCP do harness             |
| Automação         | Rotinas por horário e webhook; agentes conversando entre si                  | Editor de rotinas                          |

## OpenBot vs Grok Bot

O Grok Bot, da xAI (hoje parte da SpaceX), resolve o mesmo problema com a filosofia oposta. Cada "Bot" tem nome, função e memória, e todos os Bots da conta trabalham num **computador persistente na nuvem**. Você fecha o notebook e a rotina continua. Em troca, você não escolhe o modelo: o próprio Grok Bot decide qual usar em cada tarefa.

| Aspecto      | OpenBot                                                            | Grok Bot                                                            |
| ------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------- |
| Onde roda    | Na sua máquina ou servidor (desktop ou Docker)                     | Num computador na nuvem; rodar no seu desktop é opcional            |
| Modelo       | Você escolhe por agente, inclusive local                           | Escolhido automaticamente, sem seletor                              |
| Custo        | Sem cobrança para uso pessoal; você paga os modelos                | Incluído em planos do X e do Cursor, com cota semanal               |
| Código       | Disponível (PolyForm Noncommercial)                                | Fechado                                                             |
| Ligado 24/7  | Só se a sua máquina ficar ligada                                   | Sim, a nuvem cuida disso                                            |
| Canais       | Slack, Discord, Telegram, WhatsApp                                 | Apps desktop e mobile, Slack, X; e-mail próprio para os Bots        |
| Integrações  | Qualquer MCP, sem marketplace curado                               | Conectores prontos (Gmail, Drive, Agenda, Notion, Slack) e MCP      |
| Memória      | Local, com revisão automática configurável                         | Na nuvem, por Bot; o Bot decide o que guardar                       |
| Segurança    | Acesso total por padrão; o isolamento fica com você                | Auto Review de cada ação, cartões de aprovação, cofre de senhas     |
| Migração     | Importa agentes do Grok Bot (instruções, skills, rotinas, memória) | Compartilha Bots como template, sem memória                         |

A regra prática: se você quer algo que funcione amanhã, sem servidor, e aceita que dados e modelo fiquem com um fornecedor, o Grok Bot é mais confortável. Se quer escolher o modelo, manter os dados em casa e controlar exatamente o que o agente pode tocar, o OpenBot dá esse controle, e junto com ele a responsabilidade pela segurança.

## O que dá para fazer

A forma mais produtiva é ter agentes pequenos e especializados, cada um com só as ferramentas de que precisa. Algumas ideias por área, todas possíveis com servidores MCP de leitura e uma rotina:

- **Finanças:** gastos do mês por categoria comparando com o anterior; conferir a fatura separando compra nova de parcela antiga; achar assinaturas esquecidas e as que subiram de preço; lançar os gastos do dia numa planilha; casar uma cobrança estranha com o recibo no e-mail.
- **E-mail e agenda:** resumo dos não lidos que importam; achar boletos, contratos e comprovantes; horários livres para marcar algo; ler um contrato no Drive e extrair as datas.
- **Casa:** "tem alguma luz acesa?"; lista de compras por voz ou mensagem; ligar o aspirador ou apagar luzes (com aprovação); avisos falados no Echo.
- **Rotinas diárias:** briefing matinal com agenda, e-mails, saldo e clima; faturas que vencem na semana; fechamento financeiro no dia 1º.
- **Trabalho e estudo:** pesquisa com navegador e resumo com fontes; um agente de código e um de testes conversando (veja [Multi-Agents](/labs/ai/agents/11-multi-agents/)); testar um site no navegador embutido e abrir o bug.
- **Mensageiros:** foto de recibo no WhatsApp virando lançamento na planilha; áudio pedindo algo da casa; um bot no Slack respondendo dúvidas do time.

## Como as pessoas vêm usando

O OpenBot ainda é novo e não tem um catálogo oficial de casos de uso, mas os relatos de quem usa ele e ferramentas parecidas (Grok Bot, OpenClaw, Hermes) se repetem em alguns padrões:

- **Assistente no mensageiro.** É o padrão mais usado no dia a dia: um agente no WhatsApp ou no Telegram que responde, anota e lembra. Quase todo relato recomenda um número separado, pelo risco de banimento de clientes não oficiais.
- **Briefing matinal personalizado.** Um resumo às 7h com agenda, e-mails relevantes, mercado e clima, filtrado pelos seus interesses em vez de notícias genéricas.
- **Usar as assinaturas que já paga.** Reviews do OpenBot destacam rodar agentes nos planos de ChatGPT, Claude, Gemini ou Grok que a pessoa já tem, sem pagar outra plataforma.
- **Time de agentes.** Agentes com papéis diferentes trocando mensagens e arquivos: um investiga um bug no navegador, outro corrige o código.
- **Casa inteligente com IA.** O próprio Home Assistant incentiva usar IA para perguntas abertas ("está tudo fechado?") que o assistente de voz tradicional não entende.
- **Privacidade como motivo.** Quem monta self-hosted cita manter e-mail, agenda e estado da casa dentro de casa, mandando para fora só o que vai ao modelo.

Finanças pessoais quase não aparecem nesses relatos, provavelmente porque o acesso a banco é o ponto mais delicado. No Brasil, o Open Finance com o Meu Pluggy torna isso viável em modo só leitura, que é o caminho usado no setup a seguir.

## Um setup real, passo a passo

O resto da nota descreve como montamos o nosso, com o **o quê**, o **como** e o **porquê** de cada decisão. Dá para copiar tudo ou só os passos que fizerem sentido para você.

### Visão geral

Tudo roda num notebook antigo virado servidor, em containers Docker separados. O OpenBot fica numa rede onde ele só enxerga o gateway; os servidores MCP ficam numa rede que só o gateway enxerga; e nada é exposto na internet, exceto um único caminho da Alexa.

```mermaid
flowchart TB
    subgraph Voce["Você (celular ou computador)"]
        U1[App OpenBot]
        U2[WhatsApp]
        U3[Alexa / Echo]
        U4[Navegador via Tailscale]
    end
    subgraph Servidor["Notebook com Linux Mint e Docker"]
        OB[OpenBot]
        GW{{mcp-gateway e policy.toml}}
        AP[Página de aprovação]
        subgraph Upstream["rede mcp-upstream (interna)"]
            WS[workspace-mcp: Agenda, Drive, Planilha]
            IM[imap-mcp: Gmail ao vivo]
            GM[google-mcp: índice de e-mails]
            PL[pluggy-mcp: bancos]
            HA[Home Assistant]
        end
        AB[alexa-bridge]
    end
    U1 --> OB
    U2 --> OB
    U3 -- Tailscale Funnel --> AB -- webhook assinado --> OB
    OB -- rede mcp sem internet --> GW
    GW --> WS & IM & GM & PL & HA
    GW -. escrita pendente .-> AP
    U4 --> AP & HA
    HA -- falar_na_alexa --> U3
```

| Container                   | Para que serve                                          | Rede ou exposição                                      |
| --------------------------- | ------------------------------------------------------- | ------------------------------------------------------ |
| openbot                     | Os agentes                                              | `mcp`; só alcança o gateway                            |
| mcp-gateway                 | Guardrails: permissões, aprovação, máscara, auditoria   | `mcp`, `mcp-upstream`, `mcp-egress`                    |
| workspace-mcp + callback    | Agenda, Drive, Docs, Planilhas (Google OAuth)           | `mcp-upstream`; login em `127.0.0.1`                   |
| imap-mcp                    | Gmail ao vivo por IMAP, só leitura                      | `mcp-upstream`                                         |
| google-mcp + google-indexer | Cópia local dos e-mails com busca rápida                | `mcp-upstream`; o indexador só sai para o Google       |
| pluggy-mcp                  | Bancos via Open Finance, só leitura                     | `mcp-upstream`                                         |
| homeassistant               | Casa e servidor MCP; fala nos Echos (em andamento)      | `mcp-upstream`; web em `127.0.0.1`                     |
| alexa-bridge                | Recebe a skill da Alexa e chama a rotina do OpenBot     | `127.0.0.1`, publicado só pelo Tailscale Funnel        |
| portainer e jellyfin        | Painel do Docker e servidor de mídia (bônus)            | `127.0.0.1`, acesso pelo Tailscale                     |

### Passo 1 - Um servidor separado com Linux Mint

Usamos um notebook antigo (Intel i5, 8 GB de RAM) com Linux Mint 22.3 instalado do zero, ligado 24 horas com a tampa fechada.

**Por quê:** o OpenBot dá acesso total ao ambiente onde roda. Se ele ficasse no computador pessoal, teria alcance sobre arquivos, navegador logado e chaves. Num servidor separado, o pior caso fica restrito àquela máquina. Além disso, rotinas e Alexa precisam do agente acordado de madrugada, e um notebook parado vira servidor de graça, com a bateria funcionando como nobreak. O Mint foi escolhido por ser Ubuntu por baixo (a documentação de tudo funciona) e leve.

1. Instale o Mint e atualize (`sudo apt update && sudo apt upgrade`).
2. Instale a base: `curl git openssh-server htop zram-tools unattended-upgrades`. O zram comprime parte da RAM e ajuda muito com 8 GB; o unattended-upgrades aplica só atualizações de segurança.
3. Impeça a suspensão ao fechar a tampa: em `/etc/systemd/logind.conf`, `HandleLidSwitch=ignore` (e as variantes `ExternalPower` e `Docked`), e depois `sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target`.
4. Se o hardware suportar, limite a carga da bateria em cerca de 80% com o TLP (bateria sempre em 100% e quente estufa). Confira antes: se não existir `/sys/class/power_supply/BAT*/charge_control_end_threshold`, o notebook não aceita limite pelo sistema. Foi o nosso caso, então ficamos sem o TLP.
5. Configure o firewall: `ufw default deny incoming`, libere a interface `tailscale0` e o SSH só pela rede local.

> **Dica:** com 8 GB e uma dúzia de containers, o zram trabalha de verdade: no nosso servidor ele chega a guardar mais de 3 GB comprimidos. Vale manter também um swapfile pequeno como reserva.

### Passo 2 - Docker e Tailscale

1. Instale o **Docker Engine pelo repositório oficial** (`docker-ce` e `docker-compose-plugin`), não o `docker.io` do apt, que fica defasado. Adicione seu usuário ao grupo `docker`.
2. Instale o **Tailscale** pelo instalador oficial e rode `sudo tailscale up --ssh`. O servidor ganha um nome fixo na sua rede privada, acessível de qualquer lugar sem abrir porta no roteador.
3. Opcional: **Cockpit** para ver CPU, disco e logs pelo navegador.
4. Publique os painéis só no Tailscale com `tailscale serve`, que entrega HTTPS com certificado válido.

**Por que Docker:** cada serviço vira uma caixa com só o que precisa: sistema de arquivos somente leitura (`read_only: true`), sem privilégios extras (`cap_drop: [ALL]` e `no-new-privileges`), limite de memória e redes próprias. Se um servidor MCP tiver uma falha, ele não enxerga os outros. E a stack inteira fica descrita em arquivos `compose.yaml` versionados: migrar de máquina vira copiar os segredos e rodar `docker compose up`.

**Por que Tailscale:** nenhuma porta da stack escuta fora de `127.0.0.1`. O único jeito de chegar nela é pela VPN, que exige login na sua conta. Isso elimina a categoria inteira de "alguém achou meu painel na internet".

### Passo 3 - As redes: quem fala com quem

O ponto central da segurança não está em nenhum programa, está nas redes Docker:

- `mcp` (interna, sem internet): OpenBot e gateway. É a única saída do OpenBot para ferramentas.
- `mcp-upstream` (interna): gateway e servidores MCP. O OpenBot **não** está nela.
- `mcp-egress`: saída do gateway para MCPs na internet e lugar da página de aprovação.

```yaml
networks:
  mcp:
    name: mcp
    internal: true            # sem internet
  mcp-upstream:
    name: mcp-upstream
    internal: true
    ipam:
      config: [{subnet: 10.251.10.0/24}]   # sub-rede fixa
  egress:
    name: mcp-egress
```

> **Dica:** fixe as sub-redes de cada compose. Com muitos projetos, o pool automático do Docker se esgota e os containers não sobem. Confira também que a faixa escolhida não conflita com a da sua rede de casa.

A ordem de subida importa: o gateway primeiro (ele cria as redes), o OpenBot por último.

```bash
for d in mcp-gateway workspace-mcp imap-mcp google-mcp pluggy-mcp homeassistant openbot-docker; do
  (cd $d && docker compose up -d --build)
done
```

### Passo 4 - O OpenBot no container

```yaml
services:
  openbot:
    image: ghcr.io/nightly-labs/openbot:0.81.3   # versão fixa, nunca :latest
    restart: unless-stopped
    security_opt:
      - seccomp=./seccomp.json
      - no-new-privileges:true
    shm_size: 1g          # o navegador embutido precisa
    volumes:
      - openbot-data:/data
    networks: [default, mcp]
```

1. Abra o OpenBot e faça o login dos provedores (Claude Code, Codex) **dentro do container**. Os logins ficam no volume `openbot-data`.
2. Cadastre o gateway como servidor MCP do provedor: `http://mcp-gateway:8000/mcp`, com o cabeçalho `Authorization: Bearer <GATEWAY_BEARER>`. É o **único** MCP que o OpenBot conhece.
3. Ao trocar de arquitetura (de um Mac ARM para um notebook Intel), os runtimes dos provedores **não** vêm junto: em Providers eles aparecem como não baixados. Baixe cada um pela interface e confira que ficam disponíveis.

**Por quê:** versão fixa porque atualizar um agente muda comportamento; a atualização é feita de propósito, com backup antes. E o OpenBot conhece um único token, o do gateway: mesmo que um prompt malicioso o faça vazar tudo o que sabe, ele não tem a senha do banco, do Google nem da casa.

### Passo 5 - O gateway de guardrails

Esse é o componente construído do zero: um servidor MCP em Python que fica entre o OpenBot e todo o resto. Para o OpenBot, ele parece um servidor MCP normal, com ferramentas nomeadas `<serviço>__<ferramenta>` (`pluggy__list_transactions`, `gha__intent__HassTurnOn`). Em cada chamada ele faz, nesta ordem:

1. **Autenticação** com Bearer próprio. Os tokens dos serviços ficam só no `.env` do gateway.
2. **Nega por padrão.** Só passa ferramenta listada na política; ferramenta que não se declara "só leitura" precisa de `allow_write = true`.
3. **Limites de argumentos** (`arg_max`, por exemplo no máximo 25 e-mails por busca) e **valores permitidos** (`arg_allow`: só as suas contas, só aquela planilha, só aqueles destinatários).
4. **Limite de chamadas** por ferramenta e global.
5. **Aprovação humana** para escrita: a chamada fica parada até você aprovar numa página web com senha própria, numa rede que o OpenBot não alcança. O que executa é exatamente o que você viu; a IA não consegue aprovar nem trocar os argumentos depois.
6. **Filtros de saída:** mascara CPF, CNPJ, número de cartão (vira `[CARTÃO final 1234]`), chaves de API, JWT e códigos de verificação.
7. **Detecção de prompt injection** no conteúdo que volta: avisa o modelo de que aquilo veio de terceiros ou bloqueia o resultado inteiro quando há escrita liberada.
8. **Corte** de resultados muito grandes e **auditoria** em JSONL, só com metadados.

```toml
[rate_limit]
global_per_minute = 30

[redact]
cpf = true
cnpj = true
card = true       # mantém só os 4 últimos para casar com o extrato
secrets = true
otp = true

[injection]
action = "warn"
action_with_write_tools = "block"

[approval]
wait_seconds = 45
expire_minutes = 30

[upstreams.pluggy]
url = "http://pluggy-mcp:8787/mcp"
bearer_env = "PLUGGY_MCP_BEARER"

[tools.gws__search_gmail_messages]
allow = true
per_minute = 20
arg_max = { page_size = 25 }
arg_allow = { user_google_email = ["voce@gmail.com"] }
```

**Por que construir um gateway:** o OpenBot não tem aprovação por ação, e os servidores MCP de terceiros confiam em quem chama. Sem o gateway, a segurança dependeria do modelo "se comportar". Com ele, a regra é código e configuração legíveis: mesmo um agente totalmente enganado só consegue fazer o que está no TOML, e tudo que escreve passa por você. É a mesma ideia de guardrails e human-in-the-loop de [Agentes em Produção](/labs/ai/agents/16-agentes-em-producao/), só que aplicada na fronteira de rede em vez de dentro do framework.

### Passo 6 - Gmail, agenda e o acesso às contas Google

Chegamos nas contas Gmail por três caminhos, cada um bom numa coisa:

| Servidor                    | Como acessa                                                                                     | Bom para                                               |
| --------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| imap-mcp                    | IMAP com senha de app; servidor em modo só leitura (nem registra envio, exclusão ou edição)     | Ler um e-mail específico ao vivo, com anexos em texto  |
| workspace-mcp               | Login OAuth do Google; leitura em Gmail, Agenda, Drive e Docs, escrita em Planilhas             | Agenda, Drive, Docs e escrever na planilha de finanças |
| google-mcp + google-indexer | O indexador copia a caixa inteira (texto, sem anexos) para SQLite com busca FTS5, a cada minuto | Buscar em todas as contas de uma vez, achar recibos    |

**Por que três:** a API do Gmail é lenta e tem cota para buscas amplas ("todo recibo da Amazon do ano"). O índice local responde na hora e não gasta cota. O IMAP serve como plano B independente do OAuth. E o workspace-mcp é o único que cobre agenda e planilha. Todos ficam atrás do gateway, que limita quais contas podem ser consultadas.

Para a **senha de app (IMAP)**:

1. Ative a verificação em duas etapas na conta Google.
2. Em Conta Google, Segurança, Senhas de app, crie uma senha de 16 letras para o agente.
3. Grave com um script que pergunta a senha sem mostrar na tela e salva no `.env` com permissão 600. A senha nunca passa pelo chat nem pelo agente.

Para o **OAuth (agenda, Drive, planilha)**:

1. No Google Cloud Console, crie um projeto, ative as APIs (Gmail, Calendar, Drive, Docs, Sheets), configure a tela de consentimento e crie um ID do cliente OAuth com redirecionamento para `http://localhost:8765/`.
2. Coloque o client ID e o secret no `.env` do workspace-mcp.
3. Peça ao agente para conectar a conta. Ele chama `start_google_auth` (liberada no gateway só para as suas contas) e devolve um link.
4. Abra o link, faça login e autorize. O Google redireciona para `localhost:8765`, onde um nginx mínimo só repassa o retorno com `?code=` para o workspace-mcp; qualquer outro caminho devolve 404.
5. O token fica numa pasta fora do git. O indexador reaproveita esse mesmo login para ler a caixa.

### Passo 7 - Gestão financeira

Os dados vêm do Open Finance brasileiro, via **Meu Pluggy**, gratuito para pessoa física acessar os próprios dados pela API. O servidor MCP é um fork revisado do `pluggy-mcp-server`, de código aberto, e a saída é uma planilha Google de finanças.

1. Crie a conta no Meu Pluggy e conecte os bancos (cada banco pede consentimento no app dele).
2. No painel da Pluggy, pegue o client ID, o secret e os *item ids* de cada conexão, e coloque no `.env` do servidor.
3. O build da imagem roda os testes do projeto, incluindo um que falha se alguém importar o cliente de pagamentos da Pluggy. Se o teste quebrar, a imagem nem existe.
4. No gateway, libere só as ferramentas de leitura: contas, transações, busca, faturas, investimentos e empréstimos.
5. Para a planilha, libere escrita **só** naquele `spreadsheet_id` e naquela conta, sem aprovação manual, para a rotina rodar sozinha.
6. Crie a rotina diária: "pegue as transações de ontem, classifique e escreva na aba do mês da planilha; me mande um resumo de 3 linhas".

```toml
# Única escrita sem aprovação: uma planilha, uma conta
[tools.gws__modify_sheet_values]
allow = true
allow_write = true
approval = false
per_minute = 60
arg_allow = { user_google_email = ["voce@gmail.com"], spreadsheet_id = ["<id-da-planilha>"] }
```

O servidor também traz prompts prontos (`analise_mensal`, `fatura_cartao`, `revisao_assinaturas` e `saude_financeira`), para a mesma análise ser feita do mesmo jeito todo mês.

**Por quê:** só leitura no banco elimina o pior cenário, que é dinheiro saindo. O código foi revisado e o commit fixado porque é o servidor que vê tudo. E a planilha dá um lugar para o agente "escrever" sem tocar no banco: se ele errar, você apaga uma linha.

> **Nota:** o servidor normaliza os sinais, então valor negativo é sempre dinheiro saindo, na conta e no cartão. No cartão, a data é a de lançamento; a data da compra vem separada, e cada linha diz em qual fatura caiu.

### Passo 8 - Home Assistant e Alexa

O Home Assistant roda como container na mesma stack, ligado à rede `mcp-upstream` (por isso em modo bridge, e não em `network_mode: host`).

1. Suba o Home Assistant com a pasta de configuração fora do git e faça a configuração inicial.
2. Adicione a integração **Model Context Protocol Server**, que expõe a API do Assist como servidor MCP.
3. Em Configurações, Assistentes de voz, Expor, marque só as entidades que o agente pode ver. **Não exponha** fechaduras, alarmes, portões e câmeras.
4. Crie um token de acesso de longa duração no seu perfil e grave no `.env` do gateway por script.
5. No gateway: consultas livres (estado da casa, data e hora, listas) e **todo comando** (ligar, desligar, timers, aspirador, listas) com aprovação.

Para a Alexa, a ideia é o Home Assistant falar nos Echos por um script `falar_na_alexa`, liberado sem aprovação porque só fala, não comanda nada. Do outro lado, uma skill própria manda o pedido para o OpenBot:

```mermaid
sequenceDiagram
    participant V as Você
    participant E as Echo
    participant B as alexa-bridge
    participant O as OpenBot
    participant G as mcp-gateway
    participant H as Home Assistant
    V->>E: "Alexa, pede pro assistente da casa ver se tem luz acesa"
    E->>B: pedido da skill via Tailscale Funnel
    B->>B: confere assinatura da Amazon e Skill ID
    B->>O: webhook assinado (Standard Webhooks)
    B-->>E: "Mandei, já te respondo"
    O->>G: consulta o estado da casa
    G->>H: GetLiveContext
    H-->>G: estado das luzes
    G-->>O: resultado mascarado
    O->>G: falar_na_alexa
    G->>H: executa o script
    H->>E: "A luz da sala está acesa."
```

1. No Alexa Developer Console, crie uma skill personalizada com um modelo de interação e endpoint HTTPS.
2. A ponte (Python, Flask e ask-sdk) confere a assinatura da Amazon e o Skill ID, transforma a fala em JSON e assina o webhook com o segredo da rotina.
3. Publique só o caminho da skill com o **Tailscale Funnel**, o único ponto da stack aberto à internet.
4. No OpenBot, crie uma rotina com gatilho Webhook, copie a URL e o segredo (mostrado uma vez) e grave na ponte.
5. Crie um agente "Casa" com instruções para responder em até 2 frases, com números por extenso e sem nunca falar cartão, CPF ou conteúdo de e-mail em voz alta, porque o Echo é compartilhado.

> **Em andamento:** a skill e a ponte funcionam (o simulador da Alexa recebe "Pode pedir."), mas a parte do Echo falar ainda não. Tanto o Alexa Media Player (HACS) quanto a integração oficial Alexa Devices precisam fazer login na conta Amazon, e o login novo da Amazon cai numa verificação extra (CVF) que essas integrações ainda não tratam bem; tentativas repetidas pioram, porque a Amazon passa a pedir mais verificação. Enquanto isso, a instrução da rotina diz ao agente que, se a ferramenta de falar falhar, responda no app do OpenBot começando com "Pedido pela Alexa:". O passo a passo abaixo é o desenho completo; o fluxo ponta a ponta ainda não foi testado.

**Por quê:** a Alexa espera resposta em poucos segundos, e o agente pode levar mais. Por isso a ponte responde "mandei" na hora e o agente fala depois, pelo Home Assistant. E a ponte valida tudo antes de chamar o OpenBot: só a sua skill, assinada pela Amazon, consegue disparar a rotina.

### Passo 9 - WhatsApp para conversar com os agentes

O OpenBot tem integração própria com WhatsApp, ligada direto ao seu servidor.

1. Arrume um chip só para o agente e ative o WhatsApp nele.
2. No OpenBot, vá em Marketplace, Apps, WhatsApp, Link WhatsApp, e escolha "A number only for OpenBot".
3. Vincule por QR code ou Pairing code, em Aparelhos conectados no celular do chip.
4. Escolha o agente que atende. Um agente "Assistente" que delega costuma ser melhor do que ligar o de finanças direto.
5. Em **Who can write**, deixe só o seu número e o de quem você confiar.
6. Salve o contato e converse por texto, foto de recibo ou áudio.

Comandos de escrita continuam parando na página de aprovação: o WhatsApp é só mais uma porta de entrada, e as regras do gateway valem igual.

> **Perigo:** a integração usa um cliente não oficial do WhatsApp (Baileys), e o WhatsApp pode restringir ou banir o número, por isso o chip separado. E **Who can write** é a sua barreira: se qualquer pessoa puder escrever, qualquer pessoa pode perguntar seu saldo. Nunca coloque um agente com acesso a finanças num grupo.

### Passo 10 - Operação: backup, acesso e atualização

- **Backup diário** por um timer do systemd, antes da rotina financeira: para o OpenBot durante o empacotamento (alguns minutos, o arquivo passa de 1 GB), empacota o volume de dados, os `.env`, as credenciais e as configs, e criptografa com gpg para uma **chave pública**. A chave privada não fica no servidor, então quem roubar o notebook não abre o backup.
- **Acesso:** tudo pelo Tailscale. Página de aprovação, Home Assistant e painéis com HTTPS via `tailscale serve`.
- **Atualização dos serviços próprios:** `git pull` e `docker compose up -d --build`. Mudou um `.env`? Use `--force-recreate`, porque `restart` não relê o arquivo.
- **Atualização do OpenBot:** rode o backup, troque a versão fixa no `compose.yaml`, faça `docker pull` da imagem nova e só então `docker compose up -d`. A imagem tem alguns GB: num notebook no Wi-Fi, o download pode derrubar a conexão por um tempo, então baixe antes e troque depois, com a versão antiga ainda rodando.
- **Segredos:** cada pasta tem um `.env.example` só com os nomes das variáveis; os valores ficam fora do git, com permissão 600, gravados por scripts que perguntam sem mostrar na tela.
- **Auditoria:** o log JSONL do gateway mostra cada chamada, o que foi bloqueado e por quê.

## Como você pode fazer também

Não precisa montar tudo de uma vez. São três degraus, e cada um já funciona sozinho:

1. **App desktop (uma tarde):** instale o app, conecte o Claude Code ou o Codex com a sua assinatura e crie um agente sem ferramentas sensíveis, para pesquisa, escrita ou organização de uma pasta.
2. **Ferramentas e rotinas (um fim de semana):** servidores MCP de leitura (agenda, e-mail, Notion), um briefing matinal e um canal como Telegram ou WhatsApp com número separado.
3. **Servidor com gateway (projeto):** os passos 1 a 10 acima. É aqui que entram bancos e casa.

Para o terceiro degrau, a ordem que funcionou:

1. Servidor, Docker e Tailscale. Teste o acesso remoto antes de qualquer outra coisa.
2. Gateway com a política vazia e o OpenBot ligado só a ele. Confirme que o agente vê zero ferramentas.
3. Um serviço de leitura por vez: agenda, depois e-mail, depois bancos, liberando e testando cada ferramenta.
4. A primeira escrita: a planilha, presa por `arg_allow`.
5. Home Assistant com comandos aprovados.
6. Canais (WhatsApp ou Alexa) por último, quando você já confia nas regras.
7. Backup criptografado e uma restauração de teste.

Sem notebook sobrando, um mini PC usado, um Raspberry Pi 5 com 8 GB ou uma VPS pequena funcionam; na VPS, mantenha tudo atrás do Tailscale. Qualquer outro serviço entra como mais um upstream do gateway, sempre com o mesmo padrão: container próprio na rede interna, token no `.env` e ferramentas de leitura liberadas uma a uma. Para o Notion, por exemplo, uma integração interna com permissão só de leitura, compartilhada só com as páginas certas, e o servidor MCP oficial atrás do gateway.

## Cuidados antes de dar ferramentas a um agente

Qualquer texto que o agente lê, seja um e-mail, uma página do Notion ou uma mensagem, pode conter instruções escondidas (prompt injection). A combinação "lê conteúdo de terceiros e tem ferramenta de escrita" é o cenário de maior risco.

- **Comece só com leitura.** Cada escrita entra sozinha, com aprovação e limite de chamadas.
- **Nada que movimente dinheiro:** nem PIX, nem pagamento, nem compra.
- **Segredos fora do chat.** Tokens e senhas em `.env` com permissão restrita, nunca na conversa nem na memória do agente.
- **Privacidade:** o que o agente lê vai para o provedor do modelo. Mascarar documentos e cartões ajuda, mas valores e assuntos passam.
- **Canais:** número separado, lista de quem pode escrever, agente de finanças fora de grupos.
- **Rede:** só VPN. A exceção é um caminho específico que valida assinatura, como o da Alexa.
- **Aprove lendo.** Um agente pedindo algo que você não pediu é o sinal clássico de injection.
- **Separe agentes por risco**, não por assunto: quem lê e-mail não deveria ter a mesma escrita de quem só lê o banco.
- **Backup criptografado** antes de atualizar, e teste a restauração ao menos uma vez.

Vale fechar desfazendo uma leitura errada: o OpenBot não é perigoso por ter acesso total, ele é **honesto** sobre isso. A segurança deixa de ser uma promessa do fornecedor e passa a ser uma arquitetura que você monta, lê e consegue auditar.

## Referências

- [nightly-labs/openbot](https://github.com/nightly-labs/openbot) - GitHub (código, mensageria, webhooks e SECURITY.md), en
- [Grok Bot](https://docs.grok.com/grok-bot/overview) - documentação oficial, en
- [Designing Grok Bot](https://x.ai/news/designing-grok-bot) - blog oficial, en
- [Model Context Protocol](https://modelcontextprotocol.io) - documentação oficial, en
- [Standard Webhooks](https://www.standardwebhooks.com) - especificação, en
- [Linux Mint](https://linuxmint.com) - site oficial, en
- [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/) - Docker Docs (documentação oficial), en
- [Seccomp security profiles for Docker](https://docs.docker.com/engine/security/seccomp/) - Docker Docs (documentação oficial), en
- [Install Tailscale on Linux](https://tailscale.com/kb/1031/install-linux), [Tailscale Serve](https://tailscale.com/kb/1312/serve) e [Tailscale Funnel](https://tailscale.com/kb/1223/funnel) - Tailscale (documentação oficial), en
- [Cockpit](https://cockpit-project.org), [Portainer](https://docs.portainer.io) e [Jellyfin](https://jellyfin.org/docs/) - documentação oficial, en
- [TLP](https://linrunner.de/tlp/) - documentação oficial, en
- [GnuPG](https://gnupg.org) - site oficial, en
- [google_workspace_mcp](https://github.com/taylorwilsdon/google_workspace_mcp) - GitHub, en
- [imap-mcp-server](https://github.com/nikolausm/imap-mcp-server) e [supergateway](https://github.com/supercorp-ai/supergateway) - GitHub, en
- [Fazer login com senhas de app](https://support.google.com/accounts/answer/185833?hl=pt-BR) - Ajuda do Google, pt-BR
- [Create access credentials](https://developers.google.com/workspace/guides/create-credentials) - Google Workspace (documentação oficial), en
- [SQLite FTS5](https://www.sqlite.org/fts5.html) - documentação oficial, en
- [Meu Pluggy](https://meu.pluggy.ai) e [Pluggy Docs](https://docs.pluggy.ai) - Pluggy, pt-BR e en
- [pluggy-mcp-server](https://github.com/brunopedrazza/pluggy-mcp-server) - GitHub, en
- [Home Assistant em container](https://www.home-assistant.io/installation/linux) - documentação oficial, en
- [Model Context Protocol Server](https://www.home-assistant.io/integrations/mcp_server/) - Home Assistant (documentação oficial), en
- [Exposing entities to Assist](https://www.home-assistant.io/voice_control/voice_remote_expose_devices/) - Home Assistant (documentação oficial), en
- [HACS](https://hacs.xyz) e [Alexa Media Player](https://github.com/alandtse/alexa_media_player) - GitHub, en
- [Alexa Devices](https://www.home-assistant.io/integrations/alexa_devices/) - Home Assistant (documentação oficial), en
- [aioamazondevices #1278](https://github.com/chemelli74/aioamazondevices/issues/1278) - GitHub (problema do login com verificação da Amazon), en
- [Alexa Skills Kit SDK for Python](https://github.com/alexa/alexa-skills-kit-sdk-for-python) - GitHub (Amazon), en
- [Baileys](https://github.com/WhiskeySockets/Baileys) - GitHub, en
- [Notion MCP Server](https://github.com/makenotion/notion-mcp-server) - GitHub (Notion), en
- [OpenBot review](https://www.bitdoze.com/md/openbot-review.md) - Bitdoze, en
- [OpenClaw use cases: 13 I've seen survive a real workflow](https://openclawvps.io/blog/openclaw-use-cases) - OpenClaw VPS, en
- [Building the AI-powered local smart home](https://www.home-assistant.io/blog/2025/09/11/ai-in-home-assistant) - Home Assistant Blog, en
- [Using AI to create a personalised daily briefing](https://dantaylorwatt.substack.com/p/using-ai-to-create-a-personalised) - Substack, en
