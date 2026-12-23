# Custo e Tokens no Claude Code

## Por que o consumo cresce tão rápido

Um LLM não tem memória entre chamadas. Para o Claude "lembrar" da conversa, o Claude Code manda de novo, a cada mensagem, tudo o que está no contexto: o prompt de sistema, o seu CLAUDE.md, as definições das ferramentas e dos servidores MCP, o histórico da conversa e o resultado de cada arquivo lido ou comando executado. Se você ainda não tem claro o que é um token, a nota [Tokens em Modelos de Linguagem](/labs/ai/llm/03-tokens/) explica.

Na prática, a décima mensagem de uma sessão custa bem mais que a primeira, mesmo que você só tenha digitado "ok, segue". O que entra no contexto continua lá até você limpar ou compactar.

```mermaid
flowchart LR
    A[Mensagem 1] --> B[Contexto: sistema + CLAUDE.md + MCPs]
    B --> C[Mensagem 2]
    C --> D[Contexto anterior + resposta 1 + arquivos lidos]
    D --> E[Mensagem 3]
    E --> F[Contexto anterior + resposta 2 + logs de teste...]
```

O que segura esse custo é o **prompt caching**: o Claude Code usa cache de prompt automaticamente, então o começo da conversa, que se repete igual em toda chamada, é cobrado numa tarifa bem menor. O detalhe é que o cache expira depois de um tempo sem uso. Se você para meia hora para almoçar e volta, a primeira mensagem perde o cache e reprocessa o contexto inteiro na tarifa cheia. O mecanismo por trás do cache está em [Otimização de Inferência](/labs/ai/llm/14-otimizacao-de-inferencia/).

Daí saem as duas alavancas que aparecem no resto da nota: usar o modelo mais barato que dá conta do trabalho, e manter o contexto pequeno.

## Escolher o modelo certo para cada trabalho

A ideia é a mesma do [Model Routing](/labs/ai/llm/15-model-routing/), só que feita por você, na mão: modelo maior para o que exige raciocínio pesado, modelo menor para o resto. A comparação completa entre Haiku, Sonnet, Opus e Fable, com preços e um guia por tipo de tarefa, está em [Qual Modelo Claude Usar](/labs/ai/llm/16-qual-modelo-claude-usar/).

### Sonnet como padrão ⚙️

O Sonnet dá conta da maior parte do dia a dia (implementar uma função, ajustar um teste, revisar um trecho) e custa bem menos que o Opus.

```bash
/model sonnet
```

Digitar `/model <nome>` troca o modelo e já salva a escolha como padrão para as próximas sessões (o campo `model` nas suas configurações de usuário). Se o projeto ou a sua empresa definir um `model` nas configurações deles, esse valor volta a valer quando você abre uma sessão nova.

### Opus só para planejar 🧠

Planejar uma mudança grande é onde um modelo mais forte faz diferença. Executar o plano já definido, nem tanto. O alias `opusplan` junta os dois:

```bash
/model opusplan
```

Com ele, o Claude Code usa o Opus enquanto você está no plan mode (Shift+Tab alterna entre os modos) e troca para o Sonnet quando o plano é aprovado e começa a execução.

### E o `/advisor`?

Talvez você encontre por aí a dica de usar `/advisor opus`. O advisor é uma ferramenta em que o modelo principal (por exemplo, o Sonnet) consulta um segundo modelo, igual ou mais forte, em momentos-chave: antes de escolher uma abordagem, quando um erro se repete e antes de dar a tarefa como concluída. O advisor recebe a conversa inteira e devolve uma orientação. Quem decide a hora de consultar é o próprio modelo, não há configuração para forçar ou limitar as chamadas, e cada consulta gasta tokens na tarifa do modelo advisor, além do consumo normal.

⚠️ O advisor está **descontinuado**: ele deixa de funcionar em 5 de janeiro de 2027 (20 de janeiro de 2027 para organizações Enterprise faturadas pelo AWS Marketplace). A própria documentação diz que o Claude Code foi otimizado para rodar sem ele e recomenda escolher um único modelo forte com `/model`. Se você ativou, desligue com:

```bash
/advisor off
```

### Não troque de modelo no meio da conversa

O cache de prompt é por modelo. Trocar de Sonnet para Opus no meio de uma sessão longa faz o novo modelo processar o contexto inteiro do zero, sem cache. Escolha o modelo no começo da tarefa e, se precisar trocar, aproveite uma troca de assunto (com `/clear`, mais abaixo) para fazer isso.

## Haiku nos subagents de tarefas mecânicas ⚡

Subagents, apresentados em [Harness na Prática](/labs/ai/agents/18-harness-no-claude-code/), são assistentes com prompt, ferramentas e **modelo** próprios. Por padrão, um subagent roda no mesmo modelo da conversa que o chamou. Se a conversa está no Opus, o subagent que só faz `grep` em logs também roda no Opus.

Para mudar isso, use o campo `model` no frontmatter do arquivo do subagent, em `.claude/agents/<nome>.md` (só no projeto) ou `~/.claude/agents/<nome>.md` (em todos os seus projetos):

```markdown
---
name: leitor-de-logs
description: Lê logs e saídas de teste e devolve só os erros relevantes.
model: haiku
---

Você lê logs longos e responde com um resumo curto dos erros encontrados...
```

O campo aceita `haiku`, `sonnet`, `opus`, `fable`, um ID completo de modelo (como `claude-opus-5-5`) ou `inherit`, que é o mesmo que omitir o campo. O Haiku vai bem em buscas, leitura de logs e tarefas mecânicas, em que não há muito o que raciocinar.

💡 O subagent nativo **Explore**, que o Claude usa para vasculhar o código, roda no modelo da conversa principal, então não usa o Haiku por padrão. Para mudar isso, crie um subagent seu chamado `Explore` com `model: haiku`: um subagent de usuário ou de projeto com o mesmo nome substitui o nativo e mantém o modelo que você definiu.

Subagents também ajudam por outro motivo: tudo o que é volumoso (a saída de uma suíte de testes, um log de mil linhas) fica no contexto do subagent, e só o resumo volta para a conversa principal. Esse resumo é o que vai ser reenviado nas próximas mensagens, não as mil linhas.

## Nível de esforço por tarefa

Além do modelo, dá para ajustar o quanto ele "pensa" antes de responder. O comando `/effort` aceita cinco níveis, e quanto mais alto, mais tokens de raciocínio o modelo gasta:

```bash
/effort low
```

Os níveis são `low`, `medium`, `high`, `xhigh` e `max`, e quais estão disponíveis depende do modelo. Nos modelos da família 5 (Fable 5.2, Opus 5.5, Sonnet 5.5 e Haiku 5.5), o padrão é `medium`.

A documentação dá uma orientação geral: `low` para trocas rápidas que você revisa passo a passo, `medium` para o trabalho do dia a dia com escopo claro, `high` quando verificar o resultado importa (como corrigir um bug num código que já existe), `xhigh` para raciocínio mais profundo e `max` para problemas difíceis que você quer que o Claude resolva sozinho, como procurar vulnerabilidades.

Traduzindo isso em tarefas concretas, uma divisão que circula bastante é esta (os exemplos são ilustrativos, não uma tabela oficial):

| Nível    | Exemplos de tarefa                                                                                                                   |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `low`    | classificar e-mails e mensagens, tirar dados de nota fiscal e PDF, resumir reunião, traduzir texto, pesquisa em massa com subagentes |
| `medium` | escrever e-mail, post ou proposta, montar fórmula e planilha, corrigir bug pequeno, automação do dia a dia                           |
| `high`   | criar funcionalidade nova, caçar bug difícil, analisar dados e montar relatório, planejar projeto                                    |
| `xhigh`  | agente trabalhando sozinho por mais de 30 minutos, reorganizar um sistema com muitos arquivos, migrar banco de dados, app do zero    |
| `max`    | problema que nada resolveu, decisão de arquitetura crítica, auditoria de segurança                                                   |

Guarde o `max` para o extremo mesmo. A documentação avisa que ele pode ter retorno decrescente e tende a pensar demais (overthinking): você paga muito mais tokens por uma resposta que, em tarefa comum, sai igual no `high`.

## Higiene de contexto

Como o contexto é reenviado a cada mensagem, mantê-lo enxuto é a economia que mais rende no dia a dia.

### `/clear` ao trocar de tarefa

Terminou o bug e vai começar outra coisa sem relação? Rode `/clear`. Ele começa uma conversa limpa e não custa nada. Sem ele, o histórico inteiro do bug anterior continua sendo enviado (e cobrado) em cada mensagem da tarefa nova.

### `/compact` em conversas longas

Quando a tarefa ainda é a mesma, mas a conversa ficou enorme, `/compact` substitui o histórico por um resumo. Dá para dizer o que preservar:

```bash
/compact foque nas decisões tomadas e nos arquivos alterados
```

O Claude Code também compacta sozinho quando o contexto chega perto do limite. Um detalhe: para resumir, ele precisa ler a conversa inteira, então compactar um contexto gigante é, ele mesmo, uma requisição grande. Compactar mais cedo, com um foco claro, sai mais barato que esperar o limite.

### `/context` e `/usage`: veja antes de otimizar

- `/context` mostra o que está ocupando o contexto agora: prompt de sistema, ferramentas, MCPs, CLAUDE.md, mensagens.
- `/usage` mostra o consumo. Nos planos Pro, Max, Ultra, Team e Enterprise, ele também mostra quanto do uso recente veio de cada skill, subagent, plugin e servidor MCP, o que ajuda a achar o vilão.

### CLAUDE.md enxuto, fluxos em skills

O CLAUDE.md é carregado em toda sessão, inteiro. A recomendação é mantê-lo abaixo de umas 200 linhas, só com o essencial. Instruções para fluxos específicos (como fazer deploy, como escrever uma migração) ficam melhor em [Agent Skills](/labs/ai/agents/09-agent-skills/), que só entram no contexto quando são usadas.

### MCPs desligados, CLI quando der

Cada servidor [MCP](/labs/ai/agents/06-mcp/) ativo coloca as descrições das ferramentas dele no contexto. Rode `/mcp`, veja o que está configurado e desligue o que você não está usando. Quando existe uma CLI para o mesmo serviço, como `gh`, `aws` ou `gcloud`, ela costuma gastar menos contexto que o servidor MCP equivalente, porque o Claude só chama o comando quando precisa.

## Hábitos que evitam idas e voltas

Toda resposta errada que você precisa corrigir é mais uma rodada pagando o contexto inteiro. Dois hábitos cortam boa parte disso.

**Prompts específicos.** "Melhora esse código" obriga o Claude a ler meio projeto para adivinhar o que você quer. "Adicione validação de e-mail na função `login` em `auth.ts`; está pronto quando o teste `auth.test.ts` passar" diz o arquivo, o objetivo e o critério de pronto, e ele vai direto ao ponto.

**Corrigir a rota cedo.** Viu que o Claude pegou o caminho errado? Aperte Esc na hora para parar. Depois, `/rewind` (ou Esc duas vezes) volta a conversa e o código para um checkpoint anterior, e você recomeça dali com uma instrução melhor, em vez de empilhar correções em cima de um contexto que já está poluído.

## Ferramentas da comunidade

Quando os recursos nativos não bastam, a comunidade tem projetos que atacam o mesmo problema por fora do Claude Code: proxies que compactam a saída de comandos antes de ela entrar no contexto, sandboxes que guardam logs gigantes e devolvem só o trecho relevante, roteadores que mandam prompts simples para modelos mais baratos. Eles estão reunidos, com os cuidados para instalar, em [Skills e Ferramentas da Comunidade para Agentes de Código](/labs/ai/agents/26-skills-e-ferramentas-para-agentes-de-codigo/).

## Referências

- [Manage costs effectively](https://code.claude.com/docs/en/costs) - Anthropic (Claude Code Docs), en
- [Model configuration](https://code.claude.com/docs/en/model-config) - Anthropic (Claude Code Docs), en
- [Advisor](https://code.claude.com/docs/en/advisor) - Anthropic (Claude Code Docs), en
- [Create custom subagents](https://code.claude.com/docs/en/sub-agents) - Anthropic (Claude Code Docs), en
- [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) - Anthropic (Claude Platform Docs), en
