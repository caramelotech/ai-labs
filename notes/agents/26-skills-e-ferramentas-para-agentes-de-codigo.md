# Skills e Ferramentas da Comunidade para Agentes de Código

## Antes de instalar qualquer coisa

O Claude Code e os outros agentes de código vêm prontos para usar, mas boa parte do que deixa eles melhores no seu dia a dia vem da comunidade. São repositórios no GitHub que ensinam o agente a desenhar telas com mais critério, a escrever menos código, a revisar segurança ou a gastar menos tokens. Esta nota é um mapa desses projetos, separados pelo problema que cada um resolve.

Quase tudo aqui chega em um destes três formatos:

- **Skill:** uma pasta com um `SKILL.md` e, às vezes, scripts e arquivos de apoio. O agente carrega quando o pedido bate com a descrição. Detalhes em [Agent Skills](/labs/ai/agents/09-agent-skills/).
- **Plugin:** um pacote que junta skills, comandos, hooks e subagentes numa instalação só, distribuído por um "marketplace" (que no fundo é um repositório).
- **Servidor MCP:** um programa que dá ao agente ferramentas novas, como buscar componentes num catálogo ou consultar um grafo do código. Detalhes em [MCP](/labs/ai/agents/06-mcp/).

Onde cada uma dessas peças fica no disco está em [Harness na Prática](/labs/ai/agents/18-harness-no-claude-code/). Os comandos de instalação mais comuns são estes (cada README diz qual usar):

```bash
# skill, pelo instalador da comunidade
npx skills add nutlope/hallmark

# plugin, dentro do Claude Code
/plugin marketplace add pbakaus/impeccable

# servidor MCP, no terminal
claude mcp add context-mode -- npx -y context-mode
```

⚠️ Dois cuidados antes de instalar. Primeiro, quase todo projeto famoso tem cópias com o mesmo nome em outras contas do GitHub, e nem toda cópia é inofensiva: instale a partir do repositório oficial (os links abaixo foram conferidos) e leia os arquivos antes, como explicado em [Cuidado com a origem da Skill](/labs/ai/agents/09-agent-skills/). Segundo, os números de economia que esses projetos anunciam ("60-90% menos tokens", "99% menos bytes") vêm de benchmarks dos próprios autores. Podem ser verdade no cenário deles e bem diferentes no seu.

## Design e interface sem cara de IA

Peça uma landing page para um agente sem dar direção nenhuma e ele tende a entregar sempre a mesma coisa: gradiente roxo, texto com brilho, emoji nos títulos, cards idênticos em fileira. A comunidade chama isso de **AI slop**. As skills desta seção existem para tirar o agente desse piloto automático.

- **[Hallmark](https://github.com/Nutlope/hallmark):** skill "anti-AI-slop" para Claude Code, Cursor e Codex. Além do modo padrão de construir, tem modos para refazer uma tela (redesign), auditar uma tela que já existe (audit) e estudar uma referência visual, como um print ou uma URL, para extrair o estilo dela (study).
- **[Impeccable](https://github.com/pbakaus/impeccable):** dá ao agente um vocabulário de design. Você pede para ele dar polimento ou ousar mais, e usa os comandos de crítica e auditoria para pegar os vícios de IA antes de publicar.
- **[unslop](https://github.com/heydamir/unslop):** pega uma interface com cara de "vibecoded" e a transforma numa interface com identidade própria. Ele parte do produto para achar uma direção e só depois mexe em espaçamento, cores, ícones, texto, tipografia e movimento.
- **[UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill):** em vez de um fluxo de revisão, é uma base de conhecimento de UI/UX que o agente consulta ao construir telas para várias plataformas.
- **[21st MCP](https://github.com/21st-dev/magic-mcp)** (antigo Magic MCP): servidor MCP que deixa o agente buscar e gerar componentes React/Tailwind a partir do catálogo do 21st.dev, sem sair do editor. A configuração recomendada é `npx @21st-dev/cli@latest init --client claude`.
- **[Astryx](https://github.com/meta/astryx):** este não é uma skill, é um design system aberto e customizável que já vem preparado para ser usado por agentes. Faz sentido quando você quer que o agente monte telas a partir de componentes consistentes, em vez de inventar estilo a cada pedido.
- **[Hairline](https://github.com/lucasmarkes/hairline):** biblioteca de figuras isométricas feitas de linhas finas, que reagem ao ponteiro do mouse (para React ou qualquer página com DOM). Acompanha uma skill que cria figuras novas no mesmo estilo. É mais um recurso visual pronto do que um revisor de design.
- **[avoid-slop](https://github.com/shannhk/avoid-slop):** um diretório com curadoria de ferramentas abertas contra conteúdo com cara de IA, bom ponto de partida para achar outras.

Na prática, Hallmark, Impeccable e unslop disputam o mesmo espaço. Teste um de cada vez numa tela real sua: instalar os três juntos tende a gerar instruções que brigam entre si.

## Processo de engenharia e qualidade do código

Aqui o foco sai da tela e vai para o jeito de trabalhar: quanto código o agente escreve, quando ele planeja, como ele testa e revisa.

- **[Ponytail](https://github.com/DietrichGebert/ponytail):** faz o agente pensar como "o dev sênior mais preguiçoso da sala": a menor mudança que resolve o problema por completo, sem abstração nem dependência que ninguém pediu, e uma resposta que dá para entender numa leitura só.
- **[Skills do Matt Pocock](https://github.com/mattpocock/skills):** as skills que o autor usa no próprio dia a dia, com hábitos de engenharia como planejar antes de codar e testar de verdade.
- **[Superpowers](https://github.com/obra/superpowers):** mais que uma skill solta, é um framework de skills com uma metodologia inteira: brainstorm antes de criar, plano escrito, TDD, depuração sistemática e revisão de código, cada etapa com sua skill.
- **[andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills):** um único CLAUDE.md com regras tiradas das armadilhas que Andrej Karpathy observou em LLMs escrevendo código. Bom exemplo de como um arquivo de instruções curto já muda o comportamento.
- **[gstack](https://github.com/garrytan/gstack):** comandos que funcionam como papéis (`/review` procura bugs no diff, `/qa` testa, um guarda bloqueia comandos destrutivos) e um fluxo para abrir PRs que carregam as evidências dos testes.
- **[GSD Core](https://github.com/open-gsd/gsd-core)** (o antigo get-shit-done, que mudou de repositório) e **[vibeflow](https://github.com/pe-menezes/vibeflow):** os dois seguem o **spec-driven development**, em que você escreve primeiro uma especificação do que construir e o agente implementa a partir dela.
- **[claude-code-harness](https://github.com/Chachamaru127/claude-code-harness):** um harness em cima do Claude Code com um ciclo autônomo de planejar, executar e revisar.
- **[i-have-adhd](https://github.com/ayghri/i-have-adhd):** muda o formato das respostas para que a conclusão venha primeiro e não fique enterrada no meio de parágrafos longos.

## Revisão de segurança

A **[security audit skill da Cloudflare](https://github.com/cloudflare/security-audit-skill)** transforma o agente num auditor de segurança que trabalha em fases e usa subagentes. A ideia mais interessante está na verificação: o agente que encontra um possível problema nunca é o mesmo que o confirma. Um agente novo pega cada achado e tenta derrubá-lo lendo o código de novo, o que corta boa parte dos falsos positivos.

```mermaid
flowchart LR
    A[Agentes revisores leem o código] --> B[Lista de achados candidatos]
    B --> C[Agente verificador novo tenta refutar cada achado]
    C -->|resistiu| D[Achado no relatório]
    C -->|refutado| E[Descartado]
```

Mesmo assim, o próprio README avisa: os achados são pistas fortes tiradas da leitura do código, não prova, porque a auditoria padrão não executa nada. Confirme antes de agir. Nas medições da Cloudflare, a maioria dos achados graves era real, mas cerca de metade dos médios e baixos era ruído ou exagero.

## Contexto, tokens e custo

Cada saída de comando, log ou arquivo que o agente lê entra no contexto e é reenviada a cada mensagem, como explicado em [Custo e Tokens no Claude Code](/labs/ai/agents/19-custo-e-tokens-no-claude-code/). Estas ferramentas atacam esse volume em pontos diferentes do caminho:

```mermaid
flowchart LR
    S[Comando no terminal] -->|RTK compacta a saída| C[Contexto do agente]
    T[Tool outputs, logs, arquivos, RAG] -->|Headroom comprime| C
    G[Saída gigante] -->|Context Mode processa em sandbox e indexa| C
    C -->|NadirClaw escolhe o modelo| M[LLM]
    M -->|caveman encurta a resposta| R[Resposta]
```

- **[Context Mode](https://github.com/mksglu/context-mode):** roda as saídas grandes num subprocesso isolado (sandbox), guarda o conteúdo num índice local de busca (SQLite FTS5) e devolve ao agente só os trechos relevantes, não o log inteiro.
- **[RTK](https://github.com/rtk-ai/rtk)** (Rust Token Killer): um binário que fica entre o terminal e o agente e compacta a saída de comandos comuns (`git`, testes, build) antes que ela chegue ao contexto. No Claude Code, `rtk init --global` instala um hook que reescreve os comandos Bash. Ele só pega comandos Bash: as ferramentas internas de leitura e busca do Claude Code (Read, Grep, Glob) passam direto.
- **[Headroom](https://github.com/headroomlabs-ai/headroom):** comprime tool outputs, logs, arquivos e chunks de RAG antes de chegarem ao modelo. Funciona como biblioteca, como proxy ou como servidor MCP, e guarda os originais para que o modelo possa buscá-los se precisar.
- **[caveman](https://github.com/JuliusBrussee/caveman):** junta uma skill que deixa as respostas curtíssimas com um proxy que encolhe a saída das ferramentas, mantendo o original recuperável.
- **[NadirClaw](https://github.com/NadirRouter/NadirClaw):** um roteador de LLM que manda prompts simples para modelos baratos ou locais e os complexos para os modelos mais caros, a mesma ideia de [Model Routing](/labs/ai/llm/15-model-routing/).

Antes de instalar qualquer uma, use o que o Claude Code já tem (`/clear`, `/compact`, subagentes para saídas volumosas) e meça com `/usage`. Se o problema continuar sendo saída de comando enorme, aí essas ferramentas pagam o esforço.

## Entender o código

Quando você pede "onde isso é usado?", o agente normalmente sai fazendo `grep`, abrindo arquivo por arquivo e lendo trechos, e cada leitura vai para o contexto. As ferramentas desta seção montam antes uma representação do projeto, para o agente consultar em vez de explorar às cegas.

- **[CodeGraph](https://github.com/colbymchenry/codegraph):** cria um **grafo de conhecimento** pré-indexado do código (quem chama quem, o que depende do quê) e o mantém sincronizado quando o código muda. O agente consulta esse grafo por MCP, o que substitui boa parte do ciclo de busca e leitura feito pelo subagente Explore.
- **[Graphify](https://github.com/Graphify-Labs/graphify):** transforma o código junto com docs, schemas SQL, configurações e PDFs num grafo consultável, acionado pela skill `/graphify`.
- **[Archify](https://github.com/tt-a1i/archify):** gera diagramas interativos de arquitetura a partir do código ou de um plano, com um modo de diagnóstico da arquitetura e explicações de PRs. Útil para entender um projeto novo antes de mexer nele.

## Memória e conhecimento

- **[claude-mem](https://github.com/thedotmack/claude-mem):** registra o que o agente faz em cada sessão, comprime isso e injeta o que for relevante nas sessões seguintes. É uma implementação prática da memória de longo prazo descrita em [Memória de Agentes](/labs/ai/agents/04-memoria/).
- **[book-to-skill](https://github.com/virgiliojr94/book-to-skill):** converte livros e documentos em skills estruturadas, para o agente consultar o conhecimento sob demanda em vez de você colar capítulos no prompt.
- **[obsidian-skills](https://github.com/obsidianmd/obsidian-skills):** skills oficiais do Obsidian que ensinam o agente a trabalhar com os formatos abertos dele (Markdown, Bases, JSON Canvas). Boa combinação para quem guarda anotações num vault.
- **[notebooklm-py](https://github.com/teng-lin/notebooklm-py):** API em Python não oficial, mais uma skill, para controlar o NotebookLM do Google por código.
- **[MarkItDown](https://github.com/microsoft/markitdown):** ferramenta da Microsoft que converte PDF, Word, Excel, PowerPoint e outros formatos para Markdown, o formato que os agentes leem melhor e com menos tokens.

## Integrações, agentes prontos e templates

- **[n8n-mcp](https://github.com/czlonkowski/n8n-mcp):** servidor MCP que deixa o agente depurar, editar, validar e criar workflows numa instância do n8n.
- **[career-ops](https://github.com/career-ops-hq/career-ops):** um agente de busca de vagas montado com skills, que pontua as vagas contra o seu perfil. É um bom exemplo de agente completo feito só de skills, sem framework.
- **[OpenBot](https://github.com/openbot-hub/openbot):** roda um time de agentes (Claude Code, Codex, Gemini e Grok) num mesmo espaço de trabalho local. Tem nota própria: [OpenBot na Prática](/labs/ai/agents/25-openbot-na-pratica/).
- **[Agno](https://github.com/agno-agi/agno):** plataforma para construir agentes em Python. Entra na mesma família dos projetos de [Frameworks de Agentes](/labs/ai/agents/10-frameworks/).
- **[claude-ai-spring-boot](https://github.com/piomin/claude-ai-spring-boot):** template de configuração do Claude Code para projetos Spring Boot e cloud native, útil para ver um CLAUDE.md e skills montados para uma stack específica.

## Onde achar mais

- **[anthropics/skills](https://github.com/anthropics/skills):** o repositório oficial de Agent Skills da Anthropic. Comece por aqui quando quiser um exemplo de referência de como escrever uma skill.
- **[awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code):** lista com curadoria de skills, hooks, comandos, plugins e workflows para o Claude Code.
- **[tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills):** um registro de skills que passam por validação antes de entrar, o que ajuda com o problema de origem citado no começo.
- **[claude-codex-settings](https://github.com/fcakyon/claude-codex-settings):** configurações, plugins, hooks e agentes que o autor usa com Claude Code, Codex e Cursor. Bom para copiar ideias de setup.

## Referências

- [Extend Claude with skills](https://code.claude.com/docs/en/skills) - Anthropic (Claude Code Docs), en
- [anthropics/skills](https://github.com/anthropics/skills) - Anthropic, en
- [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) - Cloudflare, en
- [Build your own vulnerability harness](https://blog.cloudflare.com/build-your-own-vulnerability-harness) - Cloudflare Blog, en
