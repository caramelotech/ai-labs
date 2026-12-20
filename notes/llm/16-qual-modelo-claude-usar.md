# Qual Modelo Claude Usar

[Model Routing](/labs/ai/llm/15-model-routing/) explica a ideia geral: nem toda tarefa precisa do modelo mais caro. Esta nota aplica isso a uma família concreta, os modelos Claude da Anthropic, com preços, níveis de esforço e um jeito prático de decidir. Os números são da documentação oficial em dezembro de 2026. Modelos e preços mudam, então confira a página de preços antes de fechar uma conta.

## Os quatro modelos lado a lado

A família atual tem quatro modelos abertos a qualquer conta. Do mais barato ao mais capaz:

| | Haiku 5.5 | Sonnet 5.5 | Opus 5.5 | Fable 5.2 |
| --- | --- | --- | --- | --- |
| ID na API | `claude-haiku-5-5` | `claude-sonnet-5-5` | `claude-opus-5-5` | `claude-fable-5-2` |
| Feito para | Volume alto, custo baixo | Tarefas bem delimitadas, com rapidez | Dia a dia de código e trabalho complexo | O trabalho técnico mais difícil e aberto |
| Latência relativa | A menor | Baixa | Média | Média |
| Entrada / saída (US$ por milhão de tokens) | 0,10 / 0,50 até 100K tokens de prompt; 0,50 / 2,50 acima | 2 / 10 | 4 / 20 | 8 / 40 |
| Leitura de cache (US$ por milhão) | 0,01 até 100K; 0,05 acima | 0,10 | 0,20 | 0,20 |
| Janela de contexto | 1M | 1M | 1M | 1M |
| Saída máxima | 128K | 128K | 128K | 128K |
| Esforço padrão na API | `medium` | `high` | `medium` | `high` |
| Fast mode | Não | Não | Sim | Sim |

Algumas contas ajudam a ler a tabela. O Opus custa metade do Fable por token, e o Sonnet custa metade do Opus. Com prompts curtos, a entrada do Haiku sai 20 vezes mais barata que a do Sonnet.

Existe ainda o **Mythos 5.2**, com a mesma capacidade do Fable 5.2, mas liberado só para organizações aprovadas nos programas de verificação da Anthropic, como o de cibersegurança. Para quem está começando, ele não entra na conta.

Se "token" e "janela de contexto" ainda soam abstratos, [Tokens](/labs/ai/llm/03-tokens/) explica os dois.

## Escolher pela tarefa

A documentação oficial resume assim: a maioria das cargas começa no **Opus 5.5**. A partir dele você desce quando a tarefa é simples e sobe quando ela é difícil demais.

```mermaid
flowchart TD
    S[Comece no Opus 5.5, esforço medium] --> Q{Como é a tarefa?}
    Q -->|Bem delimitada: bug, feature pequena, chat| SO[Desça para o Sonnet 5.5]
    Q -->|Simples e em volume: classificar, extrair, rotear| H[Desça para o Haiku 5.5]
    Q -->|Muito difícil ou longa, e o Opus em high não deu conta| F[Suba para o Fable 5.2]
    Q -->|Cabe no Opus| O[Fique no Opus 5.5]
```

O artigo do blog de desenvolvedores da Anthropic traz uma tabela de ponto de partida por tipo de tarefa. Em português:

| Tarefa | Comece com | Esforço inicial |
| --- | --- | --- |
| Engenharia do dia a dia, depuração, feature que vira vários PRs | Opus 5.5 | `medium`, depois `high` |
| Classificar, rotear, etiquetar, extrair dados em volume | Haiku 5.5 | `medium` |
| Subagents de busca, leitura de logs, resumos | Haiku 5.5 ou Sonnet 5.5 | padrão do modelo |
| Chat e sessões interativas | Sonnet 5.5 (Haiku 5.5 em chat simples e de volume alto) | `low` ou `medium` |
| Código bem delimitado: corrigir bug, iterar numa feature, implementar a partir de spec | Sonnet 5.5 | `medium`, depois `high` |
| Documentos, slides e planilhas do dia a dia | Sonnet 5.5 | `high` |
| Tarefas de agente repetidas (investigar, revisar, rascunhar) | Sonnet 5.5 | `medium` |
| Computer use e fluxos com muita imagem | Opus 5.5 | `medium` |
| Refatoração grande, migração, planejar arquitetura, coordenar muitos subagents | Fable 5.2 | `medium`, depois `high` |
| Pesquisa profunda, análise científica ou quantitativa | Fable 5.2 | `medium`, depois `high` |
| Não sabe | Opus 5.5 | `medium` |

Repare que a tabela fala em começar. A escolha final sai de medição, assunto do fim desta nota.

## Esforço antes de modelo

Além do modelo, você escolhe o **esforço** (*effort*): quanto o modelo raciocina antes de responder. Os níveis são `low`, `medium`, `high`, `xhigh` e `max`. Mais esforço gasta mais tokens e costuma acertar mais. Menos esforço sai mais rápido e mais barato. Na API, o nível vai no campo `output_config.effort` da requisição:

```python
import anthropic

client = anthropic.Anthropic()

resposta = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=16000,
    output_config={"effort": "medium"},
    messages=[{"role": "user", "content": "Revise esta função e aponte bugs: ..."}],
)
```

No Claude Code, o mesmo controle fica no comando `/effort`, já explicado em [Custo e Tokens no Claude Code](/labs/ai/agents/19-custo-e-tokens-no-claude-code/).

### Ajuste o esforço primeiro

A regra prática da documentação: **ajustar o esforço costuma funcionar melhor que trocar de modelo**. Subir um nível é uma mudança pequena, e trocar de modelo muda preço, latência e comportamento de uma vez.

Esse vale até o `high`. Daí para cima, um nível a mais pode custar tanto quanto um modelo maior. Nos testes de SWE-bench Pro publicados pela Anthropic, o Opus 5.5 em `xhigh` acertou cerca de 1,4 ponto a mais que em `high` e custou 2,5 vezes mais. Então, se você já passou do `high`, teste o modelo de cima com um esforço **menor** antes de ir ao `max`.

### Quando o modelo não dá conta

Antes de trocar de modelo, siga esta ordem:

1. Garanta que o modelo consegue **verificar o próprio trabalho**: um teste, um build ou um script que diga se o resultado está certo. Muitas falhas somem só com isso.
2. Suba o esforço um nível.
3. Só então passe para o modelo de cima, com um esforço menor do que você estava usando no modelo menor.

### Rode barato e repita só as falhas

Quando dá para checar o resultado automaticamente (testes passam ou não, JSON valida ou não), existe um atalho: rode tudo em esforço baixo e repita em `high` só o que falhou. No exemplo da Anthropic, num subconjunto do SWE-bench Pro, o Opus 5.5 em `low` com as falhas repetidas em `high` resolveu cerca de 97% das tarefas a uns US$ 0,17 cada. Rodar tudo em `high` resolveu 95,3% a uns US$ 0,29. Saiu mais barato e acertou um pouco mais.

É o mesmo raciocínio do roteamento em cascata de [Model Routing](/labs/ai/llm/15-model-routing/), só que variando o esforço no lugar do modelo.

## Os trade-offs

### Custo por tarefa concluída, não por token

O preço por token engana. Um modelo barato que erra e precisa de três tentativas pode sair mais caro que um modelo caro que acerta de primeira. Um modelo mais capaz também costuma resolver a tarefa com menos tokens. Compare sempre **quanto custou cada tarefa terminada e correta**.

Na hora de estimar, preste atenção nas tarefas mais difíceis do seu conjunto: elas concentram o gasto. Num benchmark de busca com 20 problemas citado pela Anthropic, dois problemas sozinhos ficaram com 43% do custo.

### Latência x acerto

Quando tem gente esperando a resposta (chat, autocomplete, atendimento), a latência pesa mais que o último ponto de acerto. Para esses casos, o artigo sugere começar no Sonnet 5.5 em `low` ou `medium`. Em tarefas que rodam sozinhas por minutos ou horas, ninguém está olhando o relógio e vale gastar em acerto.

Opus 5.5 e Fable 5.2 também têm o **fast mode**, que gera a saída até 2,5 vezes mais rápido em troca de um preço mais alto.

### Contexto x custo

Os quatro modelos aceitam 1M de tokens de contexto, mas contexto grande cobra em toda chamada. O cache de prompt alivia: reler do cache custa uma fração do preço de entrada.

O Haiku 5.5 tem um detalhe que muda a conta: acima de 100K tokens de prompt, o preço dele fica cinco vezes maior. Ele compensa mais com prompts curtos. Se toda chamada vai carregar um contexto longo, compare Haiku e Sonnet pelo custo por tarefa concluída antes de decidir.

## Misturar modelos

Você não precisa usar um modelo só. Os jeitos mais comuns de combinar:

### Troque em pausas naturais

O cache de prompt pertence ao modelo que o gravou. Trocar de modelo no meio de uma conversa longa faz o novo modelo processar tudo de novo, sem cache. Troque quando uma etapa termina, por exemplo entre planejar e executar, e leve para a nova etapa um resumo curto em vez da conversa inteira.

### Subagents em modelos menores

Um [subagent](/labs/ai/agents/11-multi-agents/) roda no próprio contexto e é cobrado pelo preço do próprio modelo. Dê aos modelos menores o trabalho fácil de conferir (buscar, ler logs, resumir) e deixe edições e decisões com o modelo principal. No Claude Code, o modelo do subagent fica no frontmatter do arquivo dele:

```markdown
---
name: log-reader
description: Lê a saída de testes e logs e lista cada caso que falhou. Use depois de rodar os testes.
tools: Read, Grep, Glob, Bash
model: haiku
---

Leia os logs. Para cada falha, informe o arquivo, o nome do teste e a primeira linha do erro.
Não edite arquivos.
```

### Advisor e workers baratos

Na **advisor tool**, ainda em beta, um modelo executa a tarefa e consulta um modelo mais forte nos momentos difíceis. Os resultados variam: no guia de custo da Anthropic, nenhuma das quatro combinações testadas superou com clareza o executor sozinho. Teste no seu caso antes de adotar.

O caminho inverso costuma render mais: um modelo forte coordena e vários modelos menores fazem o trabalho braçal. Num teste interno da Anthropic, um Opus 5.5 coordenando até 25 workers Sonnet 5.5 custou cerca de um terço a menos que o Opus 5.5 sozinho, com resultado parecido. Se o trabalho é uma única cadeia de passos dependentes ou cabe numa janela de contexto, a orquestração não compensa. Use um agente só.

## Antes de migrar e medir

### Confira a compatibilidade

Trocar o ID do modelo nem sempre basta. Alguns pontos que quebram código existente:

- Opus 5.5 e Fable 5.2 pensam sempre (*adaptive thinking*). Tentar desligar o thinking neles devolve erro.
- No Haiku 5.5, mudar `temperature`, `top_p` ou `top_k` do valor padrão devolve erro 400. O antigo `budget_tokens` do Haiku 4.5 deu lugar ao esforço.
- No Sonnet 5.5, Opus 5.5 e Fable 5.2, `tool_choice` com `any` ou `tool` devolve erro 400. Use `auto` com ferramentas `strict: true`.
- O Fable 5.2 preserva os blocos de thinking entre turnos. Se você alterar algo antes de um desses blocos no histórico, a API recusa a requisição.

O guia de migração da documentação lista todas as mudanças de cada modelo.

### Meça no seu próprio trabalho

Benchmark público serve de ponto de partida, mas quem decide é o seu caso. Um processo que se repete:

1. Separe tarefas reais do seu sistema que tenham como checar se deram certo.
2. Rode os modelos candidatos em 2 ou 3 níveis de esforço, cada um numa sessão separada.
3. Coloque num gráfico a nota de cada combinação contra o gasto e escolha a mais barata que atinge a qualidade de que você precisa.
4. Antes de trocar de vez, rode a escolhida em paralelo com a atual (*shadow*) e compare.

Montar esse conjunto de testes é o assunto de [Avaliação de LLMs](/labs/ai/llm/07-avaliacao-de-llms/).

## Referências

- [Escolhendo o modelo certo](https://platform.claude.com/docs/pt-BR/about-claude/models/choosing-a-model) - Anthropic, pt-BR
- [Esforço](https://platform.claude.com/docs/pt-BR/build-with-claude/effort) - Anthropic, pt-BR
- [Preços](https://platform.claude.com/docs/pt-BR/about-claude/pricing) - Anthropic, pt-BR
- [Otimizando custo e inteligência](https://platform.claude.com/docs/pt-BR/about-claude/models/optimizing-for-cost-and-intelligence) - Anthropic, pt-BR
- [Which Claude model should you build with?](https://claude.dev/blog/which-claude-model-should-you-build-with/) - Addy Osmani, blog de desenvolvedores da Anthropic, en
