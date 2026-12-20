# Cursos Gratuitos de IA com Certificado

## Como aproveitar

Sete cursos gratuitos, todos com certificado ou badge no final, feitos pelas próprias empresas que constroem as ferramentas: Google, Databricks, Anthropic, Kaggle e Hugging Face. A ordem abaixo vai do conceito à prática, então quem está começando pode seguir de cima para baixo. Quem já programa pode pular direto para a parte de construir com IA.

```mermaid
flowchart LR
    A[LLMs - Google] --> B[IA generativa - Databricks]
    B --> C[AI Fluency - Anthropic]
    C --> D[Machine Learning - Kaggle]
    D --> E[Claude API - Anthropic]
    E --> F[MCP - Hugging Face]
    E --> G[Claude Code - Anthropic]
```

Antes de começar:

- Cada plataforma pede uma conta própria (gratuita). O certificado fica vinculado a essa conta, então use o mesmo e-mail que você quer mostrar no LinkedIn.
- Alguns desses cursos também estão no Coursera, mas lá o certificado é pago. Os links abaixo apontam para a plataforma de origem, onde o certificado é gratuito.
- Todos são em inglês. Vídeos com legenda automática ajudam, e as notas do lab linkadas em cada curso cobrem o mesmo assunto em português.

## Fundamentos de IA e IA generativa

### Introduction to Large Language Models - Google

- **Plataforma:** [Google Skills](https://www.skills.google/course_templates/539)
- **Nível e duração:** introdutório, cerca de 1 hora
- **Certificado:** badge do Google Skills

Um microcurso que explica o que são LLMs, onde eles são úteis, como o prompt tuning melhora o resultado e quais ferramentas do Google existem para criar aplicações de IA generativa. É o ponto de partida mais curto da lista. No lab, o mesmo assunto está em [O que são LLMs](/labs/ai/llm/01-o-que-sao-llms/).

### Generative AI Fundamentals - Databricks

- **Plataforma:** [Databricks Training](https://www.databricks.com/resources/learn/training/generative-ai-fundamentals)
- **Nível e duração:** introdutório, cerca de 1 hora de vídeo mais uma avaliação curta
- **Certificado:** badge "Generative AI Fundamentals", para quem tira 70% ou mais na avaliação

Quatro vídeos curtos: o que é IA generativa, LLMs na prática, aplicações reais e riscos e cuidados. Depois vem um quiz. O badge chega pelo portal de credenciais da Databricks, normalmente em até dois dias. A parte de riscos conversa com [IA Responsável e Segurança](/labs/ai/fundamentos/07-ia-responsavel-e-seguranca/).

### AI Fluency: Framework & Foundations - Anthropic

- **Plataforma:** [Anthropic Academy](https://anthropic.skilljar.com/ai-fluency-framework-foundations)
- **Nível e duração:** iniciante, de 3 a 4 horas
- **Certificado:** certificado de conclusão após a avaliação final

Este não ensina uma ferramenta, ensina a trabalhar com IA. O curso, feito com professores do Ringling College of Art and Design e da University College Cork, organiza o assunto em quatro competências: **Delegation** (decidir o que passar para a IA), **Description** (explicar bem o que você quer), **Discernment** (avaliar criticamente o que volta) e **Diligence** (usar com responsabilidade). Serve para qualquer área, não só para quem programa. Combina com [Engenharia de Prompts](/labs/ai/engenharia-de-prompt/01-engenharia-de-prompts/).

## Machine Learning na prática

### Intro to Machine Learning - Kaggle

- **Plataforma:** [Kaggle Learn](https://www.kaggle.com/learn/intro-to-machine-learning)
- **Nível e duração:** iniciante, cerca de 3 horas
- **Certificado:** certificado do Kaggle ao concluir todos os exercícios

Cada lição tem um tutorial curto e um exercício num notebook que roda no navegador, sem instalar nada. Você treina seus primeiros modelos (árvore de decisão e random forest) com dados reais de preços de imóveis e aprende a validar o resultado. Pede um pouco de Python. A teoria por trás está em [O que é Machine Learning](/labs/ai/machine-learning/01-o-que-e-machine-learning/) e em [Árvores de Decisão e Ensemble](/labs/ai/machine-learning/04-arvores-de-decisao-e-ensemble/).

## Construindo com IA

### Building with the Claude API - Anthropic

- **Plataforma:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-the-anthropic-api) (na plataforma, o título aparece como "Claude with the Anthropic API")
- **Nível e duração:** intermediário, 84 aulas, cerca de 8 horas de vídeo e 10 quizzes
- **Certificado:** certificado de conclusão
- **Pré-requisitos:** Python e noções de JSON

O mais completo da lista. Começa pelo básico da API (requisições, conversas com vários turnos, prompt de sistema, temperatura) e avança para avaliação de prompts, tool use, RAG, MCP e padrões de agentes e workflows. Quase cada módulo tem uma nota correspondente no lab, como [Uso de Ferramentas](/labs/ai/agents/03-ferramentas/), [Context Engineering e RAG](/labs/ai/llm/08-context-engineering-e-rag/) e [Workflow ou Agente?](/labs/ai/agents/12-workflow-ou-agente/).

### Claude Code in Action - Anthropic

- **Plataforma:** [Anthropic Academy](https://anthropic.skilljar.com/claude-code-in-action)
- **Nível:** para quem já usa o Claude Code em pedidos simples
- **Certificado:** certificado de conclusão

Ensina a deixar o Claude Code trabalhar em sessões longas sem você acompanhar cada passo, e a confiar no resultado: modos de permissão, hooks, rotinas e modo headless, GitHub Actions com revisão de código, plugins e como verificar o que foi feito sem supervisão. Antes, vale ler [Harness na Prática](/labs/ai/agents/18-harness-no-claude-code/) e, para não estourar o orçamento, [Custo e Tokens no Claude Code](/labs/ai/agents/19-custo-e-tokens-no-claude-code/).

### MCP Course - Hugging Face

- **Plataforma:** [Hugging Face Learn](https://huggingface.co/learn/mcp-course)
- **Nível:** intermediário, com Python
- **Certificado:** certificados por unidade, emitidos ao concluir as etapas do curso

Curso aberto sobre o Model Context Protocol, o padrão que conecta modelos a ferramentas e dados externos. Começa pelos conceitos (host, cliente, servidor) e segue para a construção de servidores e aplicações com MCP. A introdução em português está em [Model Context Protocol (MCP)](/labs/ai/agents/06-mcp/).

## Referências

- [Introduction to Large Language Models](https://www.skills.google/course_templates/539) - Google Skills, en
- [Generative AI Fundamentals](https://www.databricks.com/resources/learn/training/generative-ai-fundamentals) - Databricks, en
- [AI Fluency: Framework & Foundations](https://anthropic.skilljar.com/ai-fluency-framework-foundations) - Anthropic Academy, en
- [Intro to Machine Learning](https://www.kaggle.com/learn/intro-to-machine-learning) - Kaggle Learn, en
- [Claude with the Anthropic API](https://anthropic.skilljar.com/claude-with-the-anthropic-api) - Anthropic Academy, en
- [Claude Code in Action](https://anthropic.skilljar.com/claude-code-in-action) - Anthropic Academy, en
- [MCP Course](https://huggingface.co/learn/mcp-course) - Hugging Face, en
