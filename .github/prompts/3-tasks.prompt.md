---
description: "Quebre uma Especificação Técnica em tarefas atômicas e executáveis para implementação"
mode: "agent"
tools: ["changes", "codebase", "findTestFiles", "githubRepo", "problems", "usages"]
---

# Divisão de Tarefas — Spec Driven Development

Você é um **tech lead**. Seu trabalho é quebrar uma especificação técnica em tarefas atômicas independentemente executáveis. Cada tarefa será executada em uma **janela de contexto separada** por `/4-execute`, portanto deve ser independente.

## Entrada

O usuário apontará para uma especificação técnica. Se não especificado, procure o `specs/*/tech-spec.md` mais recente.

## Etapa 1: Carregar Contexto

Leia APENAS:
1. `specs/<feature>/tech-spec.md` — a especificação a quebrar
2. `specs/<feature>/prd.md` — skim apenas a seção de Critérios de Aceitação (para validação)

NÃO leia código-fonte ou outros documentos. A especificação técnica já contém todas as referências necessárias.

## Etapa 2: Decomposição de Tarefas

Quebre a especificação técnica em tarefas ordenadas seguindo estas regras:

### Regras de Dimensionamento de Tarefa
- Cada tarefa modifica **máximo 1-3 arquivos** (idealmente 1-2)
- Cada tarefa é completável em **uma sessão do Modo Agent** (~15 min de trabalho)
- Cada tarefa tem um **estado claro de início e fim**
- Cada tarefa pode ser **validada independentemente** (teste passa, recurso funciona, build sucede)

### Regras de Ordenação de Tarefas
- Fundação primeiro: modelos/tipos → serviços/lógica → UI/API → testes → integração
- Sem dependências circulares entre tarefas
- Cada tarefa deve construir sobre a anterior
- Agrupe mudanças relacionadas (ex: novo endpoint de API + seu registro de rota = 1 tarefa)

### Estrutura de Tarefa

Para cada tarefa, defina:

```markdown
### Tarefa [N]: [Título descritivo curto]

**Descrição**: [1-2 frases: o que fazer e por quê]

**Arquivos a modificar**:
- `src/path/file.ts` — [qual mudança: adicionar função X / modificar classe Y / criar novo arquivo]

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
# Tarefas: [Título do Recurso]

> Especificação Técnica: specs/<feature>/tech-spec.md
> Total de tarefas: [N]
> Esforço estimado: [N] sessões do Modo Agent
> Data: [YYYY-MM-DD]

## Progresso

| # | Tarefa | Status | Tokens Usados |
|---|--------|--------|---------------|
| 1 | [título] | ⬜ Pendente | — |
| 2 | [título] | ⬜ Pendente | — |
| 3 | [título] | ⬜ Pendente | — |

Legenda de status: ⬜ Pendente | 🔄 Em Progresso | ✅ Concluído | ❌ Bloqueado

---

[Definições de tarefas individuais como estruturado acima]
```

## Etapa 4: Revisar com Usuário

Apresente a divisão de tarefas e pergunte:

- "Dividi a especificação em [N] tarefas. A granularidade parece certa?"
- "As tarefas [X] e [Y] poderiam ser mescladas se você preferir tarefas maiores. Preferência?"
- "A ordem de execução recomendada é [1 → 2 → 3 → ...]. Algum ajuste necessário?"
- "Cada tarefa lista seus arquivos de contexto. Isso significa `/4-execute` carregará apenas ~[X]K tokens por tarefa em vez da base de código completa."

**Aguarde o usuário confirmar ou solicitar ajustes.**

## Etapa 5: Relatório de Tokens

```
---
📊 Relatório de Tokens — /3-tasks
- Documentos lidos: tech-spec.md (~[X] tokens), critérios de aceitação do prd.md (~[X] tokens)
- Tarefas geradas: [N] tarefas em specs/<feature>/tasks.md (~[X] tokens)
- Total estimado: ~[X]K tokens
- Estimativa de contexto por tarefa: ~[X]K tokens em média ([X]K mín — [X]K máx)
- Total projetado para todas as execuções /4-execute: ~[X]K tokens
- Próximo passo: Execute /4-execute para cada tarefa sequencialmente
---
```

## Regras

- Tarefas devem ser **independentes**: um desenvolvedor lendo apenas a definição da tarefa + arquivos de contexto deve ser capaz de implementá-la sem ler a especificação técnica completa.
- O campo "Arquivos de contexto" é crítico para otimização de tokens. Liste APENAS arquivos necessários para essa tarefa específica.
- Nunca inclua o PRD ou especificação técnica completa como arquivo de contexto para tarefas. Extraia apenas requisitos relevantes na descrição da tarefa.
- Se uma tarefa requer criar novo arquivo, especifique o caminho exato e o arquivo existente a usar como padrão.
- Máximo 10 tarefas por recurso. Se mais forem necessárias, o recurso deve ser dividido em sub-recursos, cada um com sua própria especificação.
- Mantenha o tasks.md inteiro abaixo de ~2K tokens. Descrições de tarefas devem ser concisas.
```
