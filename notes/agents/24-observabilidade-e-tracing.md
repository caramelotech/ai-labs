# Observabilidade e Tracing de Agentes

## Por que log comum não basta

Num sistema tradicional, o caminho de uma requisição está escrito no código: dá para prever que a rota `/pedidos` chama o serviço de estoque e depois o de pagamento. Num agente, o caminho é decidido em tempo de execução pelo modelo. A mesma pergunta pode virar duas chamadas de ferramenta hoje e sete amanhã, e um log solto do tipo "erro ao chamar ferramenta" não diz por que o agente decidiu chamá-la, com quais argumentos, nem o que ele fez depois.

A nota [Agentes em Produção](/labs/ai/agents/16-agentes-em-producao/) apresenta a ideia de trace e o conjunto de práticas chamado AgentOps. Aqui o foco é como esse registro é estruturado, qual padrão a indústria está adotando e o que medir.

## Trace, span e atributos

Três termos vêm da observabilidade de sistemas distribuídos e se aplicam direto a agentes:

- **Trace:** o registro completo de uma execução, do pedido do usuário até a resposta final.
- **Span:** cada operação dentro do trace, com início, fim e duração. Spans se aninham: uma invocação do agente contém chamadas ao modelo, que levam a chamadas de ferramenta.
- **Atributos:** os dados anexados a cada span, como o modelo usado, os tokens gastos ou o nome da ferramenta.

```mermaid
flowchart TD
    A["invoke_agent atendimento<br/>(span raiz, 8,2 s)"] --> B["chat claude-sonnet<br/>1.840 tokens de entrada"]
    A --> C["execute_tool buscar_pedido<br/>0,3 s"]
    A --> D["chat claude-sonnet<br/>2.310 tokens de entrada"]
    A --> E["execute_tool emitir_reembolso<br/>erro: valor acima do limite"]
    A --> F["chat claude-sonnet<br/>resposta final"]
```

Olhando um trace desses, dá para responder perguntas que o log comum não responde: em qual passo o tempo foi gasto, qual chamada ao modelo consumiu mais tokens, e o que o agente fez depois que a ferramenta de reembolso falhou. Para cada passo, vale registrar pelo menos:

- o que entrou e o que saiu (mensagens, argumentos e resultado da ferramenta), quando isso puder ser guardado
- modelo e parâmetros usados
- tokens de entrada, de saída e lidos do cache
- duração e status (sucesso ou erro, com a mensagem)
- identificadores que ligam tudo: da conversa, do usuário (pseudonimizado) e da versão do prompt

## O padrão OpenTelemetry para GenAI

O **OpenTelemetry** (OTel) é o padrão aberto mais usado para coletar traces, métricas e logs, suportado pela maioria das ferramentas de monitoramento. Ele define **convenções semânticas**: nomes combinados para spans e atributos, para que um trace gerado pelo LangChain, pelo SDK da OpenAI ou pelo seu código caseiro tenha o mesmo formato e possa ir para qualquer ferramenta.

As convenções para IA generativa ficam no repositório `open-telemetry/semantic-conventions-genai` e ainda estão em status **Development**, ou seja, podem mudar antes de ficarem estáveis. Os nomes atuais incluem:

| O que | Exemplos de nomes |
| --- | --- |
| Spans de agente | `invoke_agent` (uma execução do agente), `create_agent` |
| Spans de ferramenta | `execute_tool`, com nome no formato `execute_tool {nome da ferramenta}` |
| Spans de modelo | inferência, com `gen_ai.operation.name` igual a `chat`, por exemplo |
| Atributos | `gen_ai.operation.name`, `gen_ai.agent.name`, `gen_ai.tool.name`, `gen_ai.conversation.id` |
| Métricas | duração de inferência, de ferramenta e do agente, tokens de entrada, de saída, de cache e de raciocínio, número de chamadas ao modelo e de ferramenta por execução |

Um detalhe de privacidade: argumentos e resultados de ferramenta, assim como o conteúdo das mensagens, são atributos **opt-in**. A especificação avisa que eles podem conter informação sensível, então só são registrados se você ligar explicitamente. Antes de ligar, decida o que pode ser guardado e por quanto tempo, e mascare dados como CPF e cartão.

## Métricas que importam

Os traces mostram uma execução de cada vez. As métricas agregadas mostram a saúde do agente ao longo do tempo:

- **Tokens e custo** por execução, separando entrada, saída e cache. Um aumento repentino costuma indicar contexto crescendo sem controle (ver [Context Engineering em Agentes](/labs/ai/agents/23-context-engineering-em-agentes/)).
- **Latência** total e por etapa. Usuário sente a total, você corrige a por etapa.
- **Chamadas de ferramenta por execução** e **taxa de erro por ferramenta**. Uma ferramenta que falha muito geralmente tem descrição ou mensagem de erro ruim (ver [Tool Design](/labs/ai/agents/22-tool-design/)).
- **Iterações até concluir**, em agentes que rodam em loop. Se a média sobe, o agente está andando em círculos, tema de [Loop Engineering](/labs/ai/agents/21-loop-engineering/).
- **Taxa de escalonamento para humano** e de tarefas abandonadas.

## Ferramentas

Não é preciso montar isso do zero. As ferramentas mais citadas:

- **LangSmith:** da equipe do LangChain, integra direto com LangChain e LangGraph, mas aceita outros frameworks.
- **Langfuse:** open source e com opção de hospedar na própria infraestrutura, o que ajuda quando os traces não podem sair da empresa. Aceita dados no formato OpenTelemetry.
- **Arize Phoenix:** open source, também baseado em OpenTelemetry, forte em análise de traces e avaliação.

Se o seu ambiente já usa uma ferramenta de observabilidade com suporte a OpenTelemetry, instrumentar o agente seguindo as convenções de GenAI permite mandar os traces para lá sem trocar de ferramenta.

## Do trace para a melhoria

Coletar traces só vale se alguém olhar. Uma rotina que funciona:

1. Amostre uma parte dos traces de produção e revise de tempos em tempos, com prioridade para os que terminaram em erro, demoraram demais ou receberam avaliação ruim do usuário.
2. Quando achar um caso em que o agente errou, transforme-o em caso de teste no dataset de evals descrito em [Agentes em Produção](/labs/ai/agents/16-agentes-em-producao/). Assim o mesmo erro não volta sem ninguém perceber.
3. Compare as métricas antes e depois de cada mudança de prompt, modelo ou ferramenta.

```mermaid
flowchart LR
    A[Traces de produção] --> B[Amostragem e revisão]
    B --> C[Caso de erro vira teste]
    C --> D[Dataset de evals]
    D --> E[Mudança no agente]
    E --> A
```

## Referências

- [Semantic conventions for generative AI](https://github.com/open-telemetry/semantic-conventions-genai) - OpenTelemetry, en
- [Langfuse Documentation](https://langfuse.com/docs) - Langfuse, en
- [Arize Phoenix Documentation](https://arize.com/docs/phoenix) - Arize AI, en
- [LangSmith Observability](https://docs.langchain.com/langsmith/observability) - LangChain, en
