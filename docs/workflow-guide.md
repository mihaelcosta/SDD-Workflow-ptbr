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
│  Gera documentação do projeto (~5-8K tokens) │
│  Lê: estrutura do projeto inteira            │
│  Saída: docs/*.md                            │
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
│  Lê: definição da tarefa + apenas arquivos   │
│      de contexto                             │
│  Saída: alterações de código                 │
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
- **Mantenha documentação atualizada**. Após implementar um recurso, atualize `docs/architecture.md` se a estrutura do sistema mudou.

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
