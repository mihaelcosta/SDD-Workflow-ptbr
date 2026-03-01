# Fluxo SDD — Spec Driven Development para GitHub Copilot

Um modelo de fluxo reutilizável que maximiza a qualidade do desenvolvimento otimizando a janela de contexto do GitHub Copilot através do refinamento progressivo de especificações.

## O Fluxo

```
/0-bootstrap → /1-prd → /2-tech-spec → /3-tasks → /4-execute
```

| Etapa | Comando | Entrada | Saída | Custo de Contexto |
|------|---------|-------|--------|-------------|
| 0 | `/0-bootstrap` | Base de código do projeto | `docs/*.md` | ~5-8K tokens |
| 1 | `/1-prd` | Descrição do recurso | `specs/<feature>/prd.md` | ~2-3K tokens |
| 2 | `/2-tech-spec` | PRD | `specs/<feature>/tech-spec.md` | ~4-5K tokens |
| 3 | `/3-tasks` | Especificação técnica | `specs/<feature>/tasks.md` | ~1-2K tokens |
| 4 | `/4-execute` | Número da tarefa | Alterações de código | ~5-10K tokens |

Cada etapa reduz o contexto. Quando chega ao momento da execução, apenas ~8% da janela de contexto de 128K é usada para especificações, deixando 92% para o código real.

## Guia Rápido

### 1. Copie para seu projeto

```bash
# Copie os arquivos de fluxo para seu projeto
cp -r .github/ /path/to/your-project/.github/
cp -r specs/ /path/to/your-project/specs/
cp -r docs/workflow-guide.md /path/to/your-project/docs/
```

### 2. Gere documentação do projeto

Abra VS Code com Copilot → Abra o Chat do Copilot → Digite `/0-bootstrap`

### 3. Construa um recurso

```
/1-prd        →  Descreva seu recurso, responda perguntas
/2-tech-spec  →  Revise a abordagem técnica, responda trade-offs
/3-tasks      →  Confirme a divisão de tarefas
/4-execute    →  Execute tarefas uma por uma (novo chat por tarefa)
```

## Documentação de Projeto Obrigatória

Antes de executar o fluxo (gerada por `/0-bootstrap`):

| Documento | Caminho | Propósito |
|----------|------|---------|
| Resumo do Projeto | `docs/project-brief.md` | O que o projeto faz e para quem |
| Arquitetura | `docs/architecture.md` | Stack tecnológico, estrutura, padrões |
| Padrões de Código | `docs/coding-standards.md` | Convenções, nomenclatura, testes |
| Referência de API | `docs/api-reference.md` | Endpoints e contratos (se aplicável) |
| Schema de Banco de Dados | `docs/database-schema.md` | Modelos e relações (se aplicável) |
| Configuração de Ambiente | `docs/environment-setup.md` | Como executar o projeto |

## Princípios-Chave

1. **Especificação Primeiro** — Nenhum código sem uma especificação aprovada
2. **Contexto Mínimo** — Cada etapa carrega apenas o que precisa
3. **Pergunte, Não Assuma** — Cada etapa faz perguntas esclarecedoras antes de prosseguir
4. **Qualidade Sobre Velocidade** — Correção e manutenibilidade superam velocidade
5. **Rastreamento de Tokens** — Cada etapa relata o consumo de tokens para consciência de custo

## Estrutura de Arquivos

```
seu-projeto/
├── .github/
│   ├── copilot-instructions.md        ← Regras globais de comportamento do Copilot
│   ├── prompts/
│   │   ├── 0-bootstrap.prompt.md      ← comando /0-bootstrap
│   │   ├── 1-prd.prompt.md            ← comando /1-prd
│   │   ├── 2-tech-spec.prompt.md      ← comando /2-tech-spec
│   │   ├── 3-tasks.prompt.md          ← comando /3-tasks
│   │   └── 4-execute.prompt.md        ← comando /4-execute
│   └── instructions/
│       └── specs.instructions.md      ← Auto-aplicado ao editar specs/
├── specs/
│   └── <feature-name>/
│       ├── prd.md                     ← Gerado por /1-prd
│       ├── tech-spec.md               ← Gerado por /2-tech-spec
│       └── tasks.md                   ← Gerado por /3-tasks, atualizado por /4-execute
└── docs/
    ├── project-brief.md               ← Gerado por /0-bootstrap
    ├── architecture.md                ← Gerado por /0-bootstrap
    ├── coding-standards.md            ← Gerado por /0-bootstrap
    ├── api-reference.md               ← Gerado por /0-bootstrap (se aplicável)
    ├── database-schema.md             ← Gerado por /0-bootstrap (se aplicável)
    ├── environment-setup.md           ← Gerado por /0-bootstrap
    └── workflow-guide.md              ← Guia de uso detalhado
```

## Guia Detalhado

Veja [docs/workflow-guide.md](docs/workflow-guide.md) para o guia de fluxo completo, incluindo resolução de problemas e personalização.
