# Tool Design: Projetando Ferramentas para Agentes

## Ferramenta para agente não é wrapper de API

A nota [Uso de Ferramentas](/labs/ai/agents/03-ferramentas/) mostra o mecanismo: o modelo recebe um nome, uma descrição e um schema, decide chamar, e o sistema executa. **Tool design** é o passo seguinte: como desenhar essas ferramentas para que um agente as use bem.

A diferença começa no tipo de "cliente". Uma API comum é um contrato entre dois sistemas determinísticos: o mesmo pedido gera sempre a mesma chamada. Uma ferramenta de agente é um contrato entre código determinístico e um modelo que não é determinístico: diante da mesma tarefa, ele pode chamar a ferramenta, chamar outra, ou não chamar nenhuma. A ferramenta precisa ser fácil de usar certo e difícil de usar errado.

O erro mais comum é pegar uma API que já existe e expor cada endpoint como ferramenta. Imagine um agente de agenda com estas três:

```text
list_users()     list_events()     create_event()
```

Para marcar uma reunião, o agente precisa listar todo mundo, listar todos os eventos, cruzar horários livres no próprio contexto e só então criar o evento. Cada listagem enche o contexto de dados que ele mal usa. Uma ferramenta só, pensada para a tarefa, resolve melhor:

```text
schedule_event(participantes, duracao_minutos, janela)
```

A regra que sai disso: **menos ferramentas, mais específicas**. Em vez de `list_contacts` (que devolve a lista inteira para o agente procurar), uma `search_contacts(nome)`. Em vez de três chamadas para montar o histórico de um cliente, uma `get_customer_context(id_cliente)`. Uma pessoa não lê a lista telefônica inteira para achar um número, e o agente também não deveria precisar.

## Nomes e namespacing

Quando o agente tem acesso a vários servidores [MCP](/labs/ai/agents/06-mcp/) ao mesmo tempo, os nomes começam a colidir: o Asana tem um `search`, o Jira tem um `search`, o GitHub tem um `search`. Agrupar as ferramentas por serviço e por recurso, com um prefixo comum, deixa claro o que cada uma faz:

```text
asana_search          jira_search
asana_projects_search asana_users_search
```

Prefixo ou sufixo (`asana_search` ou `search_asana`) parece detalhe, mas a Anthropic relata que a escolha muda o resultado de forma diferente em cada modelo. Escolha um padrão, aplique em tudo e teste.

## Devolver contexto que o agente usa

O que a ferramenta devolve entra no contexto do agente e é lido como qualquer outro texto. Por isso, o retorno deve trazer campos com significado para quem vai raciocinar sobre eles: `nome`, `tipo_de_arquivo`, `url_da_imagem`, em vez de `uuid`, `mime_type` e `256px_image_url`. Identificadores técnicos opacos fazem o agente inventar ou trocar valores; resolver um UUID para um nome legível reduz esse tipo de alucinação.

Quando o agente às vezes precisa de detalhe (o ID para encadear numa próxima chamada) e às vezes não, uma saída é deixar ele escolher o formato com um parâmetro:

```python
from enum import Enum

class ResponseFormat(Enum):
    DETALHADO = "detailed"   # inclui IDs para chamadas seguintes
    CONCISO = "concise"      # só o conteúdo legível
```

No exemplo da Anthropic, a resposta detalhada de uma busca em threads de chat ocupava 206 tokens e a concisa, 72, cerca de um terço.

## Eficiência de tokens

Uma ferramenta que pode devolver resultados enormes precisa de freios embutidos: **paginação**, **filtros**, **seleção de intervalo** (linhas 100 a 200 de um log) e **truncamento**, sempre com valores padrão sensatos. O Claude Code, por exemplo, limita a resposta de uma ferramenta a 25.000 tokens por padrão.

Quando truncar, avise. Uma resposta que termina com "mostrando 50 de 3.200 resultados; use o parâmetro `filtro` ou `pagina` para refinar" ensina o agente a fazer buscas menores e mais certeiras, em vez de pedir tudo de novo. O custo dessas respostas grandes, reenviadas a cada mensagem, é o assunto de [Custo e Tokens no Claude Code](/labs/ai/agents/19-custo-e-tokens-no-claude-code/).

## Erros que ensinam o agente a acertar

A nota de ferramentas já recomenda devolver o erro como observação em vez de travar o processo. O passo seguinte é escrever um erro que diga **como corrigir**. Compare:

```text
Error 400: invalid parameter
```

```text
O parâmetro "data" precisa estar no formato AAAA-MM-DD, por exemplo "2026-12-20".
Recebido: "20/12/2026".
```

O primeiro faz o agente chutar outra coisa. O segundo resolve na próxima tentativa. Traceback inteiro e código de erro sem explicação gastam tokens e não ajudam.

## Descrição da ferramenta como onboarding

A descrição e o schema são o manual que o agente lê antes de usar a ferramenta. A Anthropic sugere escrever como se fosse explicar a ferramenta para uma pessoa recém-contratada no time: deixe explícito o que é conhecimento implícito para você, como formatos de consulta, termos do domínio e como os recursos se relacionam.

Alguns cuidados práticos:

- Parâmetros sem ambiguidade: `user_id` em vez de `user` (é o nome? o e-mail? o ID?).
- Schema estrito, com tipos, enums e campos obrigatórios, para o modelo não ter espaço para inventar formato.
- Ferramentas que apagam, enviam ou alteram algo devem ser marcadas como tal. O MCP tem **anotações de ferramenta** para isso (indicar se é destrutiva ou se acessa o mundo externo), e o cliente pode pedir confirmação antes de executar, como em [Agentes em Produção](/labs/ai/agents/16-agentes-em-producao/).

Pequenos ajustes de descrição fazem diferença medível: a Anthropic atribui parte do resultado do Claude Sonnet 3.5 no benchmark SWE-bench Verified a refinamentos nas descrições das ferramentas.

## Avaliar e iterar

Você não sabe se uma ferramenta é boa até ver um agente usando. O ciclo que a Anthropic recomenda é curto:

```mermaid
flowchart LR
    A[Protótipo da ferramenta] --> B[Agente resolve tarefas reais]
    B --> C[Medir: acertos, nº de chamadas, tokens, erros]
    C --> D[Ler as transcrições]
    D --> E[Ajustar nome, descrição, retorno]
    E --> B
```

1. Monte um protótipo e teste num agente de verdade (um servidor MCP local plugado no Claude Code com `claude mcp add` já serve).
2. Escreva tarefas realistas, com vários passos, do tipo que um usuário pediria. "Marque uma reunião com a Ana semana que vem e anexe a pauta da última" testa mais que "liste os eventos".
3. Meça mais que acerto: quantas chamadas o agente fez, quantos tokens gastou, quantas vezes a ferramenta deu erro. Muitas chamadas para a mesma tarefa costumam indicar ferramenta fragmentada ou paginação ruim.
4. Leia as transcrições. O ponto em que o agente se confunde mostra qual descrição está mal escrita.
5. Guarde um conjunto de tarefas que você não usou para ajustar, para conferir que a melhoria não foi só "decorar" os exemplos. É a mesma ideia dos evals de [Agentes em Produção](/labs/ai/agents/16-agentes-em-producao/).

## Referências

- [Writing effective tools for AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents) - Anthropic Engineering, en
- [Tools - Model Context Protocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) - Model Context Protocol, en
