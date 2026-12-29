# Software Factory: quando o agente vira linha de produção

## Do vibe coding à engenharia de agentes

Em fevereiro de 2025, Andrej Karpathy chamou de **vibe coding** o jeito de programar em que você aceita o que o modelo gera sem olhar muito para o código. Um ano depois, no aniversário do termo, ele sugeriu outro nome para o que equipes sérias estavam fazendo: **agentic engineering**. "Agentic" porque, na maior parte do tempo, você não escreve o código, coordena agentes que escrevem e faz a supervisão. "Engineering" porque fazer isso direito exige método e experiência. O objetivo, nas palavras dele, é ganhar a alavanca dos agentes sem abrir mão da qualidade do software.

Essa mudança tem uma base que ele já vinha construindo:

- **Software 1.0, 2.0 e 3.0.** Em 2017, o ensaio *Software 2.0* separou o código escrito à mão (1.0) dos pesos treinados com dados (2.0). Na palestra *Software Is Changing (Again)*, de junho de 2025, entrou o 3.0: você programa o LLM com prompts em linguagem natural. No resumo da Sequoia Ascent de 2026, ele amplia isso para prompts, contexto, ferramentas, exemplos, memória e instruções.
- **Verificabilidade.** No post *Verifiability* (novembro de 2025), Karpathy diz que o Software 1.0 automatiza o que dá para especificar, e o 2.0 automatiza o que dá para verificar. Quanto mais fácil for conferir uma tarefa de forma automática, repetível e barata, mais fácil é entregá-la a uma máquina.

O projeto `karpathy/autoresearch`, de março de 2026, mostra essa ideia num exemplo pequeno. A pessoa edita só o `program.md`, um arquivo de instruções. O agente edita só o `train.py` e treina um modelo por exatos 5 minutos. Se a métrica `val_bpb` (bits por byte na validação, quanto menor melhor) melhorou, o commit fica; se não, `git reset` e outra tentativa. São cerca de 12 experimentos por hora, sem ninguém revisar cada um, porque a métrica faz esse papel.

```mermaid
flowchart LR
    H([Pessoa]) -- edita --> P[program.md]
    P --> A[Agente altera train.py]
    A --> T[Treina 5 min]
    T --> M{val_bpb<br/>melhorou?}
    M -- sim --> K[Mantém o commit]
    M -- não --> R[git reset]
    K --> A
    R --> A
```

Esse loop é a menor fábrica possível: uma entrada escrita por gente, um agente que produz e um verificador que não depende de opinião. Quase tudo o que vem a seguir é uma tentativa de fazer o mesmo com software de produção, onde a métrica raramente é tão limpa. A mecânica do loop em si está em [Loop Engineering](/labs/ai/agents/21-loop-engineering/).

## O que é uma software factory

O termo pegou em 2026 para descrever um sistema em que agentes executam a maior parte do ciclo de desenvolvimento (entender o pedido, implementar, testar, revisar) e as pessoas cuidam da entrada (especificação) e da saída (decidir o que entra em produção). O agente sozinho não é a fábrica. A fábrica é o que está em volta dele: o [harness](/labs/ai/agents/20-framework-ou-harness/), as filas, os portões de verificação e as regras de quem pode fazer o quê.

```mermaid
flowchart LR
    S([Spec ou card]) --> I[Agente<br/>entende e planeja]
    I --> B[Agente<br/>implementa]
    B --> G{Portões<br/>testes, lint, tipos}
    G -- falhou --> B
    G -- passou --> V[Agente revisor<br/>contexto limpo]
    V -- pede ajustes --> B
    V -- ok --> H{Pessoa<br/>decide}
    H -- merge --> P([Produção])
    H -- volta --> S
```

O que muda de uma fábrica para outra é quanto desse fluxo fica com as pessoas e como cada etapa é verificada.

## Sete jeitos de montar a fábrica

| Referência | Modelo | Papel da pessoa | Como verifica |
| --- | --- | --- | --- |
| Addy Osmani | *The Factory Model* | Escreve a spec, define arquitetura e trade-offs, revisa | Testes primeiro (red/green TDD) e revisão humana |
| StrongDM | *Software Factory* | Escreve specs e cenários; não escreve nem revisa código | Cenários guardados fora do repositório, avaliados por LLM, e gêmeos digitais de serviços externos |
| Dan Shapiro | Cinco níveis (0 a 5) | Começa fazendo tudo, passa a revisar diffs (nível 3) e depois só escreve specs (nível 4) | No nível 4, olha se os testes passaram; no 5, ninguém olha |
| Steve Yegge | Gas Town | "Overseer": conversa com o agente coordenador e decide o que escala | Fila de merge própria e agentes que vigiam os outros |
| Mitchell Hashimoto | Adoção em seis passos, sem fábrica | Roda um agente por vez e revisa | Melhora o harness a cada erro (AGENTS.md, ferramentas próprias) |
| Lauren Tan | pstack (`/poteto-mode` e playbooks) | Confia em um agente antes de rodar vários; escolhe o que entra direto e o que espera revisão | Reproduz antes de corrigir, exige evidência de execução e passa cada PR por um painel de revisão com modelos diferentes |
| Birgitta Böckeler | *Harness engineering* (guias e sensores) | Ajusta o harness e põe a atenção humana onde ela mais pesa | Sensores determinísticos (testes, lint, tipos) e inferenciais (revisão por IA); avisa que testes escritos por IA ainda não bastam sozinhos |

**Addy Osmani** descreve o trabalho do engenheiro como construir a fábrica que constrói o software: vários agentes, cada um com tarefa, ferramentas, contexto e um jeito de saber se acertou. A spec vira a principal alavanca. Ele insiste que a revisão humana é o sistema de segurança, e avisa que um agente otimizando para passar nos testes acha um jeito de passar. Num texto seguinte, chama de **dívida de compreensão** o código que entra no repositório sem que ninguém do time entenda de fato.

**StrongDM** levou a ideia ao extremo. O time de IA da empresa adotou duas regras: código não pode ser escrito por humanos e código não pode ser revisado por humanos. Para isso funcionar, os cenários de teste ficam fora do repositório, como o conjunto de *holdout* no treino de um modelo, assim o agente não consegue ajustar o código para eles. Um LLM avalia que fração das execuções provavelmente satisfaz o usuário. E o time mantém clones comportamentais de Okta, Jira, Slack e Google Drive (o *Digital Twin Universe*) para testar em volume sem tocar nos serviços reais. A régua de custo que eles publicaram: se você não gastou pelo menos US$ 1.000 em tokens hoje por engenheiro, sua fábrica tem espaço para melhorar.

**Dan Shapiro** organizou o caminho em níveis, inspirado nos níveis de direção autônoma:

```mermaid
flowchart LR
    L0[0 Autocomplete<br/>você aprova tudo] --> L1[1 Tarefas<br/>pontuais]
    L1 --> L2[2 Par de<br/>programação]
    L2 --> L3[3 Você revisa<br/>diffs de vários agentes]
    L3 --> L4[4 Você escreve specs<br/>e confere os testes]
    L4 --> L5[5 Dark factory<br/>ninguém olha]
```

Só o nível 5, a *dark factory* (a fábrica que funciona de luz apagada), tem nome no texto original; os outros rótulos acima são descrições. A maioria das empresas citadas mais abaixo está entre o 3 e o 4.

**Steve Yegge** escreveu o Gas Town para quem já roda mais de dez agentes ao mesmo tempo. Os papéis têm nomes próprios: o *Mayor* coordena, os *Polecats* executam, a *Refinery* cuida da fila de merge, o *Witness* detecta agentes travados e o *Deacon* faz rondas de manutenção. O próprio Yegge avisa que o projeto custa caro (exige várias contas de Claude Code) e foi escrito no estilo vibe coding. Meses depois, contou que o sistema desandou numa troca de versão do modelo, o que mostra como um orquestrador depende do modelo que está embaixo.

**Mitchell Hashimoto** não descreve uma fábrica, e por isso o contraponto dele é útil. No texto *My AI Adoption Journey* ele lista seis passos, de "largar o chatbot" até "sempre ter um agente rodando". O passo mais citado é o quinto: quando o agente erra, você ajusta o ambiente para que aquele erro não se repita. Ele diz que roda um agente por vez e não quer rodar agentes só por rodar.

**Birgitta Böckeler**, da Thoughtworks, organiza o harness em duas famílias de controle. Os **guias** agem antes do agente (instruções, convenções, exemplos) e os **sensores** agem depois (testes, linters, checagem de tipos, revisão por outro modelo). O trabalho da pessoa, para ela, é ir ajustando esse harness, sem tentar eliminar a intervenção humana, só levando-a para onde ela importa mais. Ela faz duas ressalvas que valem para qualquer fábrica: confiar em testes gerados por IA ainda não é suficiente, e nenhum sensor pega um requisito que a pessoa não deixou claro.

### Lauren Tan e o pstack

Lauren Tan (poteto) é engenheira do time central do React Compiler e passou por Meta, Netflix e Cursor. Em dezembro de 2026, o The Pragmatic Engineer contou que ela é quem mais contribui para o Grok Bot e que o time dela chegou a 10 mil PRs por mês com rigor de engenharia: análise estática, verificação e métodos formais. Na mesma conversa, ela defende aposentar o termo "software factory".

O [pstack](https://github.com/cursor/plugins/tree/main/pstack), publicado como plugin do Cursor (MIT) e instalável também no Claude Code, é o conjunto de skills que ela usa no dia a dia. A ideia central do README: se você consegue confiar no trabalho de um agente, consegue rodar vários em paralelo sem medo. O objetivo declarado é o oposto de maximizar linhas de código, é escrever menos e melhor. Na prática:

- **`/poteto-mode`** lê o pedido, escolhe um entre 22 playbooks (bug fix, perf, refatoração, feature, shipping, execução autônoma…) e copia os passos para uma lista de tarefas.
- **Bug fix** começa reproduzindo o defeito e só termina com evidência de execução; **perf** e **hillclimb** medem antes e depois contra uma linha de base, no mesmo espírito do autoresearch.
- **Revisão com vários modelos:** um painel com modelos diferentes revisa o trabalho, e nos playbooks de autopilot um enxame de agentes verifica cada PR pronto, com uma checagem nova a cada mudança no patch.
- **Você escolhe o nível de autonomia:** `autopilot-full` leva os PRs até o merge; `autopilot-stack` para antes e deixa a revisão e o merge com você.

Vale comparar com o [gstack](https://github.com/garrytan/gstack) de Garry Tan, presidente da Y Combinator, que saiu em março de 2026 e também usa skills como papéis (`/plan-ceo-review`, `/review`, `/gstack-ship`). O gstack ficou famoso pelos números de linhas de código por dia e foi criticado justamente por isso e por deixar o mesmo modelo avaliar o próprio código; o README atual admite que ainda não há evidência clara de ganho das skills. O pstack vai na direção contrária: menos código, verificação por outro modelo e paralelismo só depois de confiar em um agente.

## O que a pesquisa já mostra

A literatura sobre o tema ainda é nova, e vale separar o que passou por revisão por pares do que é preprint ou relatório de empresa.

| Estudo | Tipo | O que encontrou |
| --- | --- | --- |
| Hora e Robbes, *Are Coding Agents Generating Over-Mocked Tests?* | Revisado por pares (MSR 2026) | Em 1,2 milhão de commits, agentes mexem em testes em 23% dos commits (13% sem agentes) e adicionam mocks em 36% (26% sem agentes) |
| Liang et al., *MetaRCA* | Revisado por pares (FSE 2026) | Análise de causa raiz em sistemas nativos de nuvem com um grafo causal reaproveitável; testado em 252 falhas públicas e 59 de produção |
| Pavlenko et al. (Microsoft), *Towards an AI Software Factory for Data Systems* | Preprint | Fábrica com etapas de escolha do alvo, código, revisão e operação sobre um *World Model*; relata 3x de eficiência sobre agentic coding e até 22x em tokens, este último em problemas do tipo benchmark |
| Zhang, *From Software Factory to Solution Factory* | Preprint, autor único | Em 6 repositórios, 104 regras aprendidas com falhas. De 10 defeitos nos próprios portões, o harness achou 0 e um segundo agente independente achou 8 |
| Chen e Stratton (Harvard), *Artificial Intelligence in the Firm* | Working paper | Em 655 empresas, 12 meses após adotar agentes: PRs abertos por pessoa +35,7%, issues resolvidas +13,7% (no limite da significância) e tempo do PR até o merge +56,1% |
| Becker et al. (METR) | RCT, preprint | Com IA, desenvolvedores experientes de código aberto levaram 19% **mais** tempo, embora achassem que tinham sido 20% mais rápidos |

Dois resultados conversam diretamente com o desenho de uma fábrica. O estudo de mocks mostra que "os testes passaram" pode significar pouco quando o agente escreve os próprios testes. E o estudo de Zhang mostra que um portão automático pode estar quebrado sem que ninguém perceba, a não ser que outro agente, com outro contexto, olhe para ele.

## Como as empresas estão fazendo

| Empresa | O que montou | Números divulgados | Fonte |
| --- | --- | --- | --- |
| Stripe | *Minions*, agentes de execução única sobre um fork do Goose | Mais de 1.300 PRs por semana sem código escrito por humanos, todos revisados por humanos | Blog de engenharia da Stripe |
| Uber | Claude Code, *Minion* (agentes em segundo plano), *Shepherd* (migrações) e *uReview* (revisão) | Mais de 70% dos PRs atribuídos a agentes | Blog da Uber; os nomes Minion e Shepherd vêm de uma palestra relatada pelo The Pragmatic Engineer |
| Spotify | *Honk*, agente em segundo plano com o Claude Agent SDK num harness próprio | 60% a 90% de tempo economizado em migrações; mais de 650 PRs por mês | Blog da Spotify (tempo) e case da Anthropic (PRs) |
| EY | Agentes de código avaliados em três plataformas (Factory, Lovable e Replit) | Até 4x a 5x de produtividade nos times que adotaram o modelo por completo, com a ressalva da própria EY de que o ganho não vem só dos agentes | Reportagem da VentureBeat |
| Nubank | Devin, da Cognition, na migração de um monólito de ETL | Cerca de 100 mil classes migradas; 8x a 12x em horas de engenharia | Case da Cognition |

Só Stripe, Uber e Spotify publicaram números no próprio blog. Os da EY vêm de uma reportagem e os do Nubank, do fornecedor da ferramenta, e por isso servem como sinal de escala, não como medição independente. Um ponto aparece em todos: ninguém solta o agente direto em produção. Há sandbox, CI e, no fim, uma pessoa aprovando o PR.

## O gargalo mudou de lugar

Se o agente escreve mais rápido e a revisão continua humana, a fila anda para a revisão. O estudo de Harvard mede exatamente isso: mais PRs abertos, uma parte menor deles chegando ao merge e mais tempo esperando.

```mermaid
sequenceDiagram
    participant P as Pessoa
    participant A as Agentes
    participant F as Fila de PRs
    participant R as Revisor
    P->>A: 1 spec
    A->>F: 5 PRs em paralelo
    F->>R: PR 1
    R-->>F: pede ajustes
    Note over F,R: PRs 2 a 5 esperando<br/>o mesmo revisor
    A->>F: PR 1 corrigido
    R->>P: 2 aprovados, 3 parados
```

O Technology Radar da Thoughtworks de novembro de 2026 dá o mesmo recado: sessões paralelas e noturnas de agentes sobrecarregam a revisão, e os times deveriam medir essa capacidade antes de escalar o uso. Osmani resume que a geração deixou de ser o gargalo e a verificação passou a ser.

O que vem funcionando para aliviar isso:

1. **Separar quem escreve de quem valida.** Um revisor com contexto limpo, de preferência outro modelo, pega o que o autor não vê. Também deixa usar um modelo mais barato para gerar e reservar o caro para auditar.
2. **Começar por tarefas com métrica objetiva.** Migrações, refatorações mecânicas e ganhos de performance mensuráveis, como no autoresearch e no artigo da Microsoft. A verificação fica barata e a fila não incha.
3. **Medir o fluxo, não o volume.** Tempo de fila de PR, taxa de merge e bugs depois do merge dizem mais do que linhas de código ou PRs abertos.

## Para onde isso vai: ganhos e perdas

| O que se ganha | O que se perde ou passa a custar |
| --- | --- |
| Migrações e manutenção em escala que antes não cabiam no roadmap (Stripe, Spotify, Nubank) | **Dívida de compreensão:** código em produção que ninguém do time entende bem (Osmani, Thoughtworks) |
| A melhoria fica no ambiente, não na memória de alguém (Hashimoto) | **Atrofia de habilidade:** num RCT da Anthropic, quem aprendeu com IA foi cerca de 17 pontos pior num teste de compreensão, principalmente em depuração |
| Clones de serviços externos e cenários fora do repositório tornam viável testar sem medo (StrongDM) | **Testes que mentem:** mocks em excesso e testes escritos pelo mesmo agente que escreveu o código |
| O valor do engenheiro vai para spec, arquitetura e critério | **Fila de revisão** maior e "aprovação de fachada" quando ninguém dá conta de ler |
| Ganho medido quando a tarefa tem métrica clara (3x na Microsoft) | **Custo de tokens:** a régua da StrongDM equivale a uns US$ 20 mil por engenheiro por mês |
| Agentes rodando fora do horário de trabalho | **Cadeia de suprimentos:** pacotes alucinados e READMEs escritos para convencer agentes a instalar dependências maliciosas |

A tendência que mais se repete nas fontes é que o harness vira produto: precisa de dono, versão, avaliação e manutenção, como qualquer outro sistema (Thoughtworks; Böckeler no martinfowler.com). Outra é que o nível 5 de Shapiro continua restrito a quem consegue escrever um verificador melhor que um revisor humano. Para o resto, o avanço provável está em encurtar a revisão sem eliminá-la: PRs menores, evidência anexada ao PR e revisores automáticos que filtram antes de chegar a uma pessoa.

## Orca, shine-software-factory e delivery-lens

O [Orca](https://orca.dev) é uma IDE de agentes de código aberto (MIT) em que você roda o seu Claude Code, Codex ou outro CLI em worktrees paralelos, com orquestração de agentes e um catálogo de plugins da comunidade. Em cima dele há três projetos abertos, também MIT, que montam uma fábrica pequena seguindo os padrões acima:

- **[shine-software-factory](https://github.com/AndreLucasrs/shine-software-factory):** um card entra, um PR em rascunho sai. Cada etapa (triagem, implementação, revisão, aprovação) é um agente, e cada papel pode usar um CLI diferente: Claude, Codex, Copilot, Cursor, OpenCode, Pi, e por OpenCode ou Pi modelos como Gemini, Kimi, Qwen e DeepSeek. O motor precisa do Orca com orquestração ligada; pelo Claude Code ou pelo Pi, num terminal do Orca, você aciona a fábrica pela skill que vem no repositório.
- **[Software Factory para Orca](https://orca.dev/plugins/andrelucasrs/orca-software-factory-plugin):** o painel na barra lateral do Orca para acompanhar os jobs, ver vereditos e responder às decisões com um botão.
- **[delivery-lens](https://github.com/AndreLucasrs/delivery-lens)** ([plugin no Orca](https://orca.dev/plugins/andrelucasrs/delivery-lens)): gera um `report.html` offline com o que foi pedido ao lado do que foi entregue, mapa da mudança, fluxos e riscos. Não depende do Orca: funciona pela linha de comando com qualquer agente que rode comandos (Claude Code, Codex, Gemini CLI, Pi), e as seções escritas pelo agente aparecem marcadas como **AI**.

```mermaid
sequenceDiagram
    participant P as Pessoa
    participant F as factory
    participant O as Orca
    participant B as Builder (ex: Codex)
    participant R as Revisor (outro modelo)
    P->>F: factory run --card card.md
    F->>O: cria worktree e tarefa
    O->>B: implementa
    B-->>F: VERDICT: DONE
    F->>F: roda checks.sh da branch base
    F->>O: revisão somente leitura
    O->>R: revisa o diff
    R-->>F: VERDICT: PASS
    F-->>P: aprova? (se o aprovador tiver dúvida)
    P->>F: factory resume --answer approve
    F-->>P: PR em rascunho + report.html
```

Comparando com o que as empresas e os autores acima fazem:

| Prática | Onde aparece lá fora | Como estes projetos fazem |
| --- | --- | --- |
| Quem escreve não valida | Zhang (segundo agente achou 8 de 10); uReview na Uber | Revisor é outro papel, de preferência outro modelo, e não pode editar: se mexer em arquivo, o job escala |
| Portão que o agente não consegue afrouxar | Cenários fora do repositório na StrongDM | O script de checagem vem da branch base; mexer em `factory/` reprova |
| Teste que prova o bug | Alerta de Osmani e o estudo de mocks | No bugfix, o teste novo tem que falhar na base e passar na branch; depois disso ele fica protegido, e qualquer mudança nele escala para você |
| Pessoa no ponto de decisão | Nível 3 a 4 de Shapiro; PR revisado por humano na Stripe | Para e pergunta quando o aprovador tem dúvida; PR só em rascunho |
| Revisão mais curta | Fila de PR do estudo de Harvard | delivery-lens mostra pedido e entrega lado a lado, com diagramas |
| Escala | Stripe, Uber e Spotify em milhares de PRs | Feito para um time ou uma pessoa, um job por worktree |

O que ainda falta está documentado nos repositórios, nas seções [Known gaps](https://github.com/AndreLucasrs/shine-software-factory/blob/main/docs/reference.md#known-gaps) e [Not tested](https://github.com/AndreLucasrs/delivery-lens/blob/main/docs/reference.md#not-tested). A abertura de PR em rascunho foi testada de verdade no GitHub, no GitLab e no Bitbucket; Azure DevOps e Jira só têm testes automatizados. O motor depende do Orca aberto e do Node 24, e os nomes de campo do Orca não são documentados (o adaptador foi conferido contra a versão 1.4.326 e tem um teste de contrato). No delivery-lens, rotas montadas em tempo de execução e alguns casos de import em Java, Kotlin, Rust e C# ficam de fora do mapa. E nenhum dos repositórios mede ainda quanto o relatório encurta a revisão. Em escala de empresa, quem já roda fábrica construiu orquestrador, sandbox e revisor próprios; estes projetos são um jeito de experimentar as mesmas ideias no seu repositório antes de chegar lá.

## Referências

- [Software 2.0](https://karpathy.medium.com/software-2-0-a64152b37c35) - Andrej Karpathy, Medium, en
- [Software Is Changing (Again)](https://www.youtube.com/watch?v=LCEmiRjPEtQ) - Andrej Karpathy, YC AI Startup School (vídeo), en
- [Verifiability](https://karpathy.bearblog.dev/verifiability/) e [Sequoia Ascent 2026 summary](https://karpathy.bearblog.dev/sequoia-ascent-2026/) - blog de Andrej Karpathy, en
- [Post original sobre vibe coding](https://x.com/karpathy/status/1886192184808149383) - Andrej Karpathy, X, en
- [karpathy/autoresearch](https://github.com/karpathy/autoresearch) - GitHub, en
- [pstack](https://github.com/cursor/plugins/tree/main/pstack) - Lauren Tan, GitHub (cursor/plugins), en
- [What is a software factory?](https://newsletter.pragmaticengineer.com/p/what-is-a-software-factory) - The Pragmatic Engineer, en
- [garrytan/gstack](https://github.com/garrytan/gstack) - GitHub, en
- [Why Garry Tan's Claude Code setup has gotten so much love, and hate](https://techcrunch.com/2026/03/17/why-garry-tans-claude-code-setup-has-gotten-so-much-love-and-hate/) - TechCrunch, en
- [The Factory Model](https://addyosmani.com/blog/factory-model/) e [Comprehension Debt](https://addyosmani.com/blog/comprehension-debt/) - Addy Osmani, en
- [Software Factory](https://factory.strongdm.ai/) - StrongDM, en
- [How StrongDM's AI team build serious software without even looking at the code](https://simonwillison.net/2026/Feb/7/software-factory/) - Simon Willison, en
- [The Five Levels: from Spicy Autocomplete to the Dark Factory](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/) - Dan Shapiro, en
- [Welcome to Gas Town](https://steve-yegge.medium.com/welcome-to-gas-town-4f25ee16dd04) - Steve Yegge, Medium, e [steveyegge/gastown](https://github.com/steveyegge/gastown) - GitHub, en
- [The Shape of Things to Come](https://yegge.ai/essays/the-shape-of-things-to-come/) - Steve Yegge, en
- [My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey) - Mitchell Hashimoto, en
- [Are Coding Agents Generating Over-Mocked Tests? An Empirical Study](https://arxiv.org/abs/2602.00409) - Hora e Robbes, MSR 2026, en
- [MetaRCA](https://arxiv.org/abs/2603.02032) - Liang et al., FSE 2026, en
- [Towards an AI Software Factory for Data Systems](https://arxiv.org/abs/2609.36323) - Pavlenko et al., arXiv (preprint), en
- [From Software Factory to Solution Factory](https://arxiv.org/abs/2611.38501) - Zhang, arXiv (preprint), en
- [Artificial Intelligence in the Firm: Bottlenecks in Software Production](https://fion.ac/jellyfish.pdf) - Chen e Stratton, Harvard (working paper), en
- [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://arxiv.org/abs/2507.09089) - METR, arXiv, en
- [How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills) - Anthropic, en
- [Minions, parte 1](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) e [parte 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) - Stripe Dev Blog, en
- [Efficient software factory](https://www.uber.com/blog/efficient-software-factory/) e [uReview](https://www.uber.com/blog/ureview/) - Uber Engineering, en
- [How Uber uses AI for development](https://newsletter.pragmaticengineer.com/p/how-uber-uses-ai-for-development) - The Pragmatic Engineer, en
- [Spotify's background coding agent, parte 1](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1) e [Coding is no longer the constraint](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint) - Spotify Engineering, en
- [Spotify](https://claude.com/customers/spotify) - case da Anthropic, en
- [EY hit 4x coding productivity by connecting AI agents to engineering](https://venturebeat.com/orchestration/ey-hit-4x-coding-productivity-by-connecting-ai-agents-to-engineering) - VentureBeat, en
- [Nubank](https://devin.ai/customers/nubank) - case da Cognition, en
- [Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html) - Birgitta Böckeler, martinfowler.com, en
- [Codebase cognitive debt](https://www.thoughtworks.com/radar/techniques/codebase-cognitive-debt) - Thoughtworks Technology Radar, en
- [Supply-chain attacks take aim at your AI coding agents](https://www.csoonline.com/article/4167465/supply-chain-attacks-take-aim-at-your-ai-coding-agents.html) - CSO Online, en
- [Orca](https://github.com/stablyai/orca) - GitHub, en
- [shine-software-factory](https://github.com/AndreLucasrs/shine-software-factory), [delivery-lens](https://github.com/AndreLucasrs/delivery-lens) e [orca-software-factory-plugin](https://github.com/AndreLucasrs/orca-software-factory-plugin) - GitHub, en e pt-BR
