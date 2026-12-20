# Context Engineering em Agentes

## Por que o agente precisa de context engineering

A nota [Context Engineering e RAG](/labs/ai/llm/08-context-engineering-e-rag/) apresenta a ideia: escolher, a cada chamada, o que o modelo enxerga. Ela também explica o **context rot**, a queda de qualidade conforme o contexto cresce. Num chatbot de pergunta e resposta, isso é um cuidado. Num agente, vira o problema principal.

O motivo é o loop. Um agente não faz uma chamada só: ele lê um arquivo, roda um comando, lê a saída, chama outra ferramenta, e cada resultado fica empilhado no contexto. Depois de uma hora trabalhando num bug, o histórico tem dezenas de arquivos lidos, logs de teste e tentativas que não deram certo. Quase nada disso ajuda na próxima decisão, mas tudo disputa a atenção do modelo.

A Anthropic descreve o contexto como um **orçamento de atenção**: um recurso finito com retorno decrescente, em que cada token novo gasta um pouco desse orçamento. Daí a definição prática de context engineering para agentes: achar o **menor conjunto de tokens com mais sinal** que leva ao resultado que você quer, e manter isso verdade ao longo de toda a execução, não só na primeira mensagem.

```mermaid
flowchart LR
    A[Contexto inicial<br/>prompt, ferramentas, exemplos] --> B[Rodada do agente]
    B --> C[Resultados de ferramentas<br/>entram no contexto]
    C --> D{Contexto ainda<br/>tem bom sinal?}
    D -->|Sim| B
    D -->|Não| E[Compactar, limpar,<br/>anotar fora ou delegar]
    E --> B
```

## O contexto inicial

Antes da primeira ação, o agente já carrega três coisas: o prompt de sistema, a descrição das ferramentas e, às vezes, exemplos.

**Prompt de sistema na altitude certa.** Existem dois jeitos de errar. Num extremo, o prompt tenta prever cada caso com regras do tipo "se acontecer X, faça Y", e quebra no primeiro caso que ninguém previu. No outro, é vago demais ("seja útil e cuidadoso") e não dá sinal nenhum. O ponto certo fica no meio: específico o bastante para guiar o comportamento, flexível o bastante para o modelo decidir. Organize em seções (com títulos Markdown ou tags XML), comece com uma versão mínima, teste e acrescente instruções só para as falhas que você de fato observou.

**Ferramentas enxutas.** Cada ferramenta ocupa contexto com nome, descrição e schema, e cada ferramenta parecida com outra cria uma decisão ambígua. A Anthropic resume assim: se uma pessoa engenheira não consegue dizer com certeza qual ferramenta usar numa situação, o agente também não vai conseguir. Como desenhar ferramentas que não brigam entre si está em [Tool Design](/labs/ai/agents/22-tool-design/).

**Exemplos canônicos em vez de lista de regras.** Para mostrar como o agente deve se comportar, alguns exemplos variados e bem escolhidos ensinam mais que uma lista enorme de casos de borda. Para o modelo, um exemplo funciona como uma imagem: mostra o padrão de uma vez.

## Recuperação just-in-time

Há duas formas de dar informação ao agente. A primeira é carregar tudo antes: buscar os documentos relevantes, colocar no prompt e só então começar. É o RAG clássico. A segunda é **just-in-time**: o agente guarda só referências leves (caminhos de arquivo, consultas salvas, links) e busca o conteúdo quando precisa dele, com as próprias ferramentas.

Pense em como você trabalha num projeto grande: você não decora o código, sabe onde as coisas ficam e abre o arquivo na hora. Nome de pasta, nome de arquivo e data de modificação já dizem muito sobre o que tem dentro, sem ler uma linha.

O Claude Code usa um modelo híbrido. O CLAUDE.md entra no contexto logo no início, porque são instruções que valem sempre. Os arquivos do projeto, não: o agente usa ferramentas como `grep` e `glob` para achar e ler só o que a tarefa pede. O que cada um desses arquivos guarda está em [Harness na Prática](/labs/ai/agents/18-harness-no-claude-code/).

A troca tem custo: buscar na hora é mais lento que já ter tudo à mão, e um agente mal orientado pode gastar várias chamadas explorando o lugar errado. Para conteúdo pequeno e estável, carregar antes ainda vale mais.

## Tarefas longas

Mesmo com tudo isso, uma tarefa que dura horas acaba enchendo o contexto. Três técnicas lidam com isso, e elas se combinam.

### Compactação e limpeza de resultados

**Compactação** é resumir o histórico quando ele se aproxima do limite e recomeçar a partir do resumo. A dificuldade está em escolher o que preservar: no Claude Code, o resumo mantém decisões de arquitetura, bugs ainda abertos e detalhes de implementação, e descarta saídas de ferramenta repetidas. Ao ajustar um prompt de compactação, a recomendação é priorizar primeiro não perder nada importante, e só depois cortar o que sobra.

A forma mais leve de compactação é a **limpeza de resultados de ferramentas**: depois que o agente já leu um log de mil linhas e tirou a conclusão, o log em si não precisa continuar no contexto. Os comandos que fazem isso na prática no Claude Code (`/compact`, `/clear`) estão em [Custo e Tokens no Claude Code](/labs/ai/agents/19-custo-e-tokens-no-claude-code/).

### Notas estruturadas fora do contexto

Em vez de confiar que o histórico vai guardar tudo, o agente escreve notas num arquivo (uma lista de tarefas, um `NOTES.md` com o que já fez e o que falta) e as lê de volta quando precisa. A nota sobrevive à compactação e até a uma sessão nova: o agente relê o arquivo e retoma de onde parou, como uma pessoa que deixa um bilhete para si mesma antes de sair. É uma forma simples da memória de longo prazo descrita em [Memória de Agentes](/labs/ai/agents/04-memoria/).

### Subagentes com contexto limpo

A terceira técnica é delegar. O agente principal passa uma subtarefa (investigar um módulo, rodar e interpretar a suíte de testes) para um **subagente**, que começa com o contexto limpo, pode gastar dezenas de milhares de tokens explorando, e devolve só um resumo condensado, geralmente de 1.000 a 2.000 tokens. O agente principal fica com a conclusão, não com a exploração inteira.

```mermaid
flowchart TD
    P[Agente principal] -->|subtarefa| S1[Subagente A<br/>contexto limpo]
    P -->|subtarefa| S2[Subagente B<br/>contexto limpo]
    S1 -->|resumo curto| P
    S2 -->|resumo curto| P
```

Qual usar? Compactação ajuda em conversas longas com muita troca de mensagens. Notas funcionam bem em trabalho iterativo com marcos claros. Subagentes rendem mais em pesquisa e análise que dá para dividir em partes independentes. A coordenação entre vários agentes em escala maior é tema de [Sistemas Multi-Agentes](/labs/ai/agents/11-multi-agents/).

O conselho geral da Anthropic vale para as três: faça a coisa mais simples que funciona. Com modelos cada vez melhores, muitas dessas técnicas viram ajuste fino, e o contexto bem cuidado desde o início resolve boa parte do problema.

## Referências

- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) - Anthropic Engineering, en
- [Writing effective tools for AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents) - Anthropic Engineering, en
