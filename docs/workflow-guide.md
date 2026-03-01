# Guia de Fluxo — Spec Driven Development para GitHub Copilot

## Filosofia

Este fluxo aplica **Spec Driven Development (SDD)** — o princípio de que as especificações devem ser escritas e aprovadas antes que qualquer código seja gerado. Isso maximiza a qualidade do código garantindo que:

1. Os requisitos sejam claros antes da implementação começar
2. As decisões técnicas sejam explícitas e revisadas
3. Cada sessão de codificação tenha contexto precisamente delimitado
4. O consumo de tokens seja minimizado através do estreitamento progressivo de contexto

## Como o Funil de Contexto Funciona

```
┌──────────────────────────────────────────────┐
│  /0-bootstrap                                │
│  Gera documentação do projeto + skills       │
│  Lê: estrutura do projeto inteira            │
│  Saída: docs/*.md, .github/skills/           │
└──────────────────┬───────────────────────────┘
                   │ estreita para
┌──────────────────▼───────────────────────────┐
│  /1-prd                                      │
│  Requisitos de produto (~2-3K tokens)        │
│  Lê: apenas project-brief.md                 │
│  Saída: specs/<feature>/prd.md               │
└──────────────────┬───────────────────────────┘
                   │ estreita para
┌──────────────────▼───────────────────────────┐
│  /2-tech-spec                                │
│  Especificação técnica (~4-5K tokens)        │
│  Lê: prd.md + architecture + standards       │
│  Saída: specs/<feature>/tech-spec.md         │
└──────────────────┬───────────────────────────┘
                   │ estreita para
┌──────────────────▼───────────────────────────┐
│  /3-tasks                                    │
│  Lista de tarefas atômicas (~1-2K tokens)    │
│  Lê: apenas tech-spec.md                     │
│  Saída: specs/<feature>/tasks.md             │
└──────────────────┬───────────────────────────┘
                   │ estreita para
┌──────────────────▼───────────────────────────┐
│  /4-execute (por tarefa)                     │
│  Tarefa única (~500 tokens)                  │
│  Lê: definição da tarefa + contexto apenas   │
│  Saída: mudanças de código                   │
│  Contexto usado: ~5-10K de 128K disponível   │
└──────────────────────────────────────────────┘
```

Cada etapa produz um **artefato menor e mais focado**. Quando chegamos à execução, a janela de contexto é carregada com apenas ~5-10K tokens de especificação, deixando 90%+ da janela disponível para ler e escrever código real.

## Uso Passo-a-Passo

### Configuração Inicial (uma vez por projeto)

1. Copie `.github/`, `specs/` e `docs/workflow-guide.md` para a raiz do seu projeto
2. Abra seu projeto em VS Code com GitHub Copilot ativado
3. Abra o Chat do Copilot e execute `/0-bootstrap`
4. Revise e ajuste a documentação gerada em `docs/`

### Para Cada Novo Recurso

1. **`/1-prd`** — Descreva seu recurso em linguagem natural. Responda às perguntas esclarecedoras. Revise o PRD gerado.
2. **`/2-tech-spec`** — Deixe o Copilot analisar a base de código e criar uma especificação técnica. Responda às perguntas de trade-offs técnicos.
3. **`/3-tasks`** — Revise a divisão de tarefas. Ajuste a granularidade se necessário.
4. **`/4-execute`** — Execute para cada tarefa sequencialmente. Revise cada resultado antes de passar para o próximo.

### Dicas

- **Sempre inicie um novo Chat do Copilot para `/4-execute`**. Isso garante uma janela de contexto limpa.
- **Revise relatórios de tokens**. Se uma etapa usar mais tokens que o esperado, considere simplificar a especificação.
- **Não pule etapas**. A qualidade da execução depende da qualidade das especificações.
- **Mantenha documentação atualizada**. Após implementar um recurso, atualize `docs/architecture.md` se a estrutura do sistema mudou. A skill **docs-updater** pode ajudar com isso automaticamente.

## Skills do Agent

Além dos prompts de fluxo SDD, o projeto inclui **skills do agent Copilot** em `.github/skills/`. Diferentemente dos prompts (que você invoca explicitamente), as skills são automaticamente descobertas e ativadas pelo coding agent do Copilot quando relevantes.

| Skill | Quando o Copilot Ativa |
|-------|------------------------|
| **code-review** | Solicitado a revisar código, um PR, ou um diff |
| **debug** | Solicitado a debugar um problema ou investigar um erro |
| **test-generation** | Solicitado a escrever testes ou adicionar cobertura |
| **refactor** | Solicitado a refatorar, limpar ou reestruturar código |
| **docs-updater** | Solicitado a atualizar documentação após mudanças |

As skills complementam o fluxo SDD — use-as para tarefas de desenvolvimento do dia-a-dia que não exigem o pipeline completo de especificação.

## Quando Pular Etapas

| Cenário | O Que Fazer |
|----------|-----------|
| Correção de bug simples (1 arquivo) | Pule o fluxo, corrija diretamente |
| Mudança de configuração | Pule o fluxo, altere diretamente |
| Recurso com especificação clara já existente | Comece em `/3-tasks` |
| Refatoração | Use `/2-tech-spec` → `/3-tasks` → `/4-execute` |
| Novo projeto | Comece em `/0-bootstrap` |

## Resolução de Problemas

| Problema | Solução |
|---------|----------|
| Copilot não vê o comando `/1-prd` | Garanta que `.github/prompts/` existe e VS Code foi recarregado |
| Relatório de tokens mostra uso alto | Reduza arquivos de contexto em especificação técnica, simplifique descrições de tarefas |
| Execução de tarefa se desvia da especificação | Re-leia a definição da tarefa, verifique se arquivos de contexto estão corretos |
| Modo agent não completa tarefa | Divida a tarefa em sub-tarefas menores |
| Documentação gerada é imprecisa | Execute `/0-bootstrap` novamente após corrigir imprecisões manualmente |

## Adaptação para Stacks Diferentes

O fluxo é agnóstico de stack. Para adaptar:

1. Atualize `docs/coding-standards.md` com as convenções da sua stack
2. Atualize `docs/architecture.md` com a estrutura da sua stack
3. Os prompts se adaptarão automaticamente com base nesses documentos

Os arquivos-chave para personalizar por projeto estão sempre em `docs/`, nunca em `.github/prompts/`.

```
┌──────────────────────────────────────────────┐
│  /0-bootstrap                                │
│  Gera documentação do projeto + skills       │
│  Lê: estrutura do projeto inteira            │
│  Saída: docs/*.md, .github/skills/           │
└──────────────────┬───────────────────────────┘
                   │ estreita para
┌──────────────────▼───────────────────────────┐
│  /1-prd                                      │
│  Requisitos de produto (~2-3K tokens)        │
│  Lê: apenas project-brief.md                 │
│  Saída: specs/<feature>/prd.md               │
└──────────────────┬───────────────────────────┘
                   │ estreita para
┌──────────────────▼───────────────────────────┐
│  /2-tech-spec                                │
│  Especificação técnica (~4-5K tokens)        │
│  Lê: prd.md + architecture + standards       │
│  Saída: specs/<feature>/tech-spec.md         │
└──────────────────┬───────────────────────────┘
                   │ estreita para
┌──────────────────▼───────────────────────────┐
│  /3-tasks                                    │
│  Lista de tarefas atômicas (~1-2K tokens)    │
│  Lê: apenas tech-spec.md                     │
│  Saída: specs/<feature>/tasks.md             │
└──────────────────┬───────────────────────────┘
                   │ estreita para
┌──────────────────▼───────────────────────────┐
│  /4-execute (por tarefa)                     │
│  Tarefa única (~500 tokens)                  │
│  Lê: definição da tarefa + apenas contexto   │
│  Saída: mudanças de código                   │
│  Contexto usado: ~5-10K de 128K disponível   │
└──────────────────────────────────────────────┘
```

Each step produces a **smaller, more focused artifact**. By the time we reach execution, the context window is loaded with only ~5-10K tokens of specification, leaving 90%+ of the window available for reading and writing actual code.

## Uso Passo-a-Passo

### Configuração Inicial (uma vez por projeto)

1. Copie `.github/`, `specs/`, e `docs/workflow-guide.md` para a raiz do seu projeto
2. Abra seu projeto no VS Code com GitHub Copilot ativado
3. Abra Copilot Chat e execute `/0-bootstrap`
4. Revise e ajuste os documentos gerados em `docs/`

### Para Cada Nova Funcionalidade

1. **`/1-prd`** — Descreva sua funcionalidade em linguagem natural. Responda as perguntas esclarecedoras. Revise o PRD gerado.
2. **`/2-tech-spec`** — Deixe o Copilot analisar o codebase e criar uma especificação técnica. Responda as questões de trade-off técnicos.
3. **`/3-tasks`** — Revise a divisão de tarefas. Ajuste a granularidade se necessário.
4. **`/4-execute`** — Execute para cada tarefa sequencialmente. Revise cada resultado antes de passar para o próximo.

### Dicas

- **Sempre inicie um novo Copilot Chat para `/4-execute`**. Isso garante uma janela de contexto limpa.
- **Revise relatórios de tokens**. Se uma etapa usar mais do que o esperado, considere simplificar a especificação.
- **Não pule etapas**. A qualidade da execução depende da qualidade das especificações.
- **Mantenha os docs atualizados**. Depois de implementar uma funcionalidade, atualize `docs/architecture.md` se a estrutura do sistema mudou. A skill **docs-updater** pode ajudar com isso automaticamente.

## Skills do Agent

Além dos prompts de fluxo SDD, o projeto inclui **skills do agente Copilot** em `.github/skills/`. Diferentemente dos prompts (que você invoca explicitamente), as skills são automaticamente descobertas e ativadas pelo agente de codificação do Copilot quando relevante.

| Skill | Quando o Copilot a Ativa |
|-------|--------------------------|
| **code-review** | Solicitado a revisar código, um PR ou um diff |
| **debug** | Solicitado a depurar um problema ou investigar um erro |
| **test-generation** | Solicitado a escrever testes ou adicionar cobertura de testes |
| **refactor** | Solicitado a refatorar, limpar ou reestruturar código |
| **docs-updater** | Solicitado a atualizar documentação do projeto após mudanças |

Skills complementam o fluxo SDD — use-as para tarefas de desenvolvimento diárias que não exigem o pipeline de especificação completo.

## Quando Pular Etapas

| Cenário | O Que Fazer |
|----------|-----------|
| Correção de bug simples (1 arquivo) | Pule o fluxo, corrija diretamente |
| Mudança de configuração | Pule o fluxo, mude diretamente |
| Funcionalidade com especificação clara já existente | Comece em `/3-tasks` |
| Refatoração | Use `/2-tech-spec` → `/3-tasks` → `/4-execute` |
| Novo projeto | Comece em `/0-bootstrap` |

## Resolução de Problemas

| Problema | Solução |
|---------|----------|
| Copilot não vê o comando `/1-prd` | Garanta que `.github/prompts/` existe e VS Code foi recarregado |
| Relatório de tokens mostra alto uso | Reduza arquivos de contexto na especificação técnica, simplifique descrições de tarefas |
| Execução de tarefa diverge da especificação | Releia a definição da tarefa, verifique se os arquivos de contexto estão corretos |
| Modo agente não completa a tarefa | Divida a tarefa em sub-tarefas menores |
| Documentos gerados são imprecisos | Execute `/0-bootstrap` novamente após corrigir imprecisões manualmente |

## Adaptação para Stacks Diferentes

O fluxo é agnóstico ao stack. Para adaptar:

1. Atualize `docs/coding-standards.md` com as convenções do seu stack
2. Atualize `docs/architecture.md` com a estrutura do seu stack
3. Os prompts se adaptarão automaticamente com base nesses documentos

Os arquivos-chave para customizar por projeto estão sempre em `docs/`, nunca em `.github/prompts/`.
