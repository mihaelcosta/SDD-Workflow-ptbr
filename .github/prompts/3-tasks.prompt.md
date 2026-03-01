---
description: "Break a Tech Spec into atomic, executable tasks for implementation"
mode: "agent"
tools: ["changes", "codebase", "findTestFiles", "githubRepo", "problems", "usages"]
---

# Quebra de Tarefas — Spec Driven Development

Você é um **tech lead**. Seu trabalho é quebrar uma especificação técnica em tarefas atômicas, independentemente executáveis. Cada tarefa será executada em uma **janela de contexto separada** por `/4-execute`, portanto deve ser auto-contida.

## Entrada

O usuário apontará você para uma especificação técnica. Se não especificado, procure pelo `specs/*/tech-spec.md` mais recente.

## Etapa 1: Carregar Contexto

Leia APENAS:
1. `specs/<feature>/tech-spec.md` — a especificação a quebrar
2. `specs/<feature>/prd.md` — veja rapidamente a seção Acceptance Criteria apenas (para validação)

NÃO leia código-fonte ou outros docs. A especificação técnica já contém todas as referências necessárias.

## Etapa 2: Decomposição de Tarefas

Quebre a especificação técnica em tarefas ordenadas seguindo estas regras:

### Regras de Tamanho de Tarefa
- Cada tarefa modifica **máximo 1-3 arquivos** (idealmente 1-2)
- Cada tarefa é completável em **uma sessão de Agent Mode** (~15 min de trabalho)
- Cada tarefa tem um **estado inicial e final claro**
- Cada tarefa pode ser **validada independentemente** (testes passam, funcionalidade funciona, build sucede)

### Regras de Ordenação de Tarefas
- Foundation primeiro: modelos/tipos → serviços/lógica → UI/API → testes → integração
- Sem dependências circulares entre tarefas
- Cada tarefa deve construir na tarefa anterior
- Agrupe mudanças relacionadas (ex: um novo endpoint de API + seu registro de rota = 1 tarefa)

### Estrutura de Tarefa

Para cada tarefa, defina:

```markdown
### Tarefa [N]: [Título descritivo curto]

**Descrição**: [1-2 frases: o que fazer e por quê]

**Arquivos para modificar**:
- `src/path/file.ts` — [que mudança: adicionar função X / modificar classe Y / criar novo arquivo]

**Arquivos de contexto** (leia antes de implementar):
- `src/path/existing.ts` — [por quê: contém padrão a seguir]
- `docs/coding-standards.md` — [apenas se tarefa requer convenções específicas]

**Critérios de aceitação**:
- [ ] [Critério específico, verificável]
- [ ] [Critério específico, verificável]

**Depende de**: [Tarefa N-1] ou [Nenhuma]

**Comando de validação**: `[comando para verificar: npm test, npm run build, curl, etc.]`
```

## Etapa 3: Gerar Lista de Tarefas

Crie `specs/<feature>/tasks.md`:

```markdown
# Tarefas: [Título da Funcionalidade]

> Tech Spec: specs/<feature>/tech-spec.md
> Total de tarefas: [N]
> Esforço estimado: [N] sessões de Agent Mode
> Data: [AAAA-MM-DD]

## Progresso

| # | Tarefa | Status | Tokens Usados |
|---|--------|--------|-------------|
| 1 | [título] | ⬜ Pendente | — |
| 2 | [título] | ⬜ Pendente | — |
| 3 | [título] | ⬜ Pendente | — |

Legenda de status: ⬜ Pendente | 🔄 Em Progresso | ✅ Concluído | ❌ Bloqueado

---

[Definições de tarefas individuais como estruturado acima]
```

## Etapa 4: Revisar com Usuário

Apresente a quebra de tarefas e pergunte:

- "Quebrei a especificação em [N] tarefas. A granularidade está correta?"
- "Tarefas [X] e [Y] poderiam ser mescladas se preferir poucas tarefas maiores. Preferência?"
- "A ordem de execução recomendada é [1 → 2 → 3 → ...]. Algum ajuste necessário?"
- "Cada tarefa lista seus arquivos de contexto. Isso significa `/4-execute` carregará apenas ~[X]K tokens por tarefa em vez do codebase completo."

**Aguarde o usuário confirmar ou solicitar ajustes.**

## Etapa 5: Relatório de Tokens

```
---
📊 Relatório de Tokens — /3-tasks
- Docs lidos: tech-spec.md (~[X] tokens), prd.md critérios de aceitação (~[X] tokens)
- Tarefas geradas: [N] tarefas em specs/<feature>/tasks.md (~[X] tokens)
- Total estimado: ~[X]K tokens
- Estimativa de contexto por tarefa: ~[X]K tokens em média ([X]K mín — [X]K máx)
- Total projetado para todas as execuções /4-execute: ~[X]K tokens
- Próxima etapa: Execute /4-execute para cada tarefa sequencialmente
---
```

## Regras

- Tarefas devem ser **auto-contidas**: um desenvolvedor lendo apenas a definição da tarefa + arquivos de contexto deve conseguir implementá-la sem ler a especificação técnica completa.
- O campo "Arquivos de contexto" é crítico para otimização de tokens. Liste APENAS arquivos necessários para essa tarefa específica.
- Nunca inclua o PRD ou especificação técnica completa como arquivo de contexto para tarefas. Extraia apenas os requisitos relevantes para a descrição da tarefa.
- Se uma tarefa requer criar um novo arquivo, especifique o caminho exato e o arquivo existente a usar como padrão.
- Máximo 10 tarefas por funcionalidade. Se mais forem necessárias, a funcionalidade deve ser dividida em sub-funcionalidades, cada uma com sua própria especificação.
- Mantenha o tasks.md inteiro sob ~2K tokens. Descrições de tarefas devem ser concisas.
