# Fluxo SDD — Spec Driven Development para GitHub Copilot

Um template de fluxo reutilizável que maximiza a qualidade de desenvolvimento otimizando a janela de contexto do GitHub Copilot através do refinamento progressivo de especificações.

## O Fluxo

```
/0-bootstrap → /1-prd → /2-tech-spec → /3-tasks → /4-execute
```

| Etapa | Comando | Entrada | Saída | Custo de Contexto |
|------|---------|---------|-------|-------------|
| 0 | `/0-bootstrap` | Codebase do projeto | `docs/*.md` | ~5-8K tokens |
| 1 | `/1-prd` | Descrição da funcionalidade | `specs/<feature>/prd.md` | ~2-3K tokens |
| 2 | `/2-tech-spec` | PRD | `specs/<feature>/tech-spec.md` | ~4-5K tokens |
| 3 | `/3-tasks` | Tech Spec | `specs/<feature>/tasks.md` | ~1-2K tokens |
| 4 | `/4-execute` | Número da tarefa | Mudanças de código | ~5-10K tokens |

Cada etapa restringe o contexto. No tempo de execução, apenas ~8% da janela de contexto de 128K é usado para especificações, deixando 92% para código real.

## Início Rápido

### 1. Copie para seu projeto

```bash
# Copie os arquivos do fluxo para seu projeto
cp -r .github/ /caminho/para/seu-projeto/.github/
cp -r specs/ /caminho/para/seu-projeto/specs/
cp -r docs/workflow-guide.md /caminho/para/seu-projeto/docs/
```

### 2. Gere documentação do projeto

Abra VS Code com Copilot → Abra Copilot Chat → Digite `/0-bootstrap`

### 3. Construa uma funcionalidade

```
/1-prd        →  Descreva sua funcionalidade, responda perguntas
/2-tech-spec  →  Revise a abordagem técnica, responda trade-offs
/3-tasks      →  Confirme a divisão de tarefas
/4-execute    →  Execute tarefas uma por uma (novo chat por tarefa)
```

## Documentação Obrigatória do Projeto

Antes de executar o fluxo (gerado por `/0-bootstrap`):

| Documento | Caminho | Propósito |
|----------|------|---------|
| Resumo do Projeto | `docs/project-brief.md` | O que o projeto faz e para quem |
| Arquitetura | `docs/architecture.md` | Stack de tecnologia, estrutura, padrões |
| Padrões de Código | `docs/coding-standards.md` | Convenções, nomenclatura, testes |
| Referência de API | `docs/api-reference.md` | Endpoints e contratos (se aplicável) |
| Esquema de Banco de Dados | `docs/database-schema.md` | Modelos e relações (se aplicável) |
| Configuração de Ambiente | `docs/environment-setup.md` | Como executar o projeto |

## Princípios-Chave

1. **Especificação Primeiro** — Nenhum código sem uma especificação aprovada
2. **Contexto Mínimo** — Cada etapa carrega apenas o que precisa
3. **Pergunte, Não Assuma** — Cada etapa faz perguntas esclarecedoras antes de prosseguir
4. **Qualidade Sobre Velocidade** — Correção e manutenibilidade superam velocidade
5. **Rastreamento de Tokens** — Cada etapa relata consumo de tokens para conscientização de custos

## Skills do Agent

O agente de codificação do Copilot ativa automaticamente essas skills quando relevante — não é necessário invocá-las manualmente.

| Skill | Ativada Quando |
|-------|---------------|
| **code-review** | Revendo código, PRs ou diffs |
| **debug** | Depurando problemas ou investigando erros |
| **test-generation** | Escrevendo testes ou adicionando cobertura |
| **refactor** | Refatorando ou reestruturando código |
| **docs-updater** | Atualizando documentação do projeto |

## Estrutura de Arquivos

```
seu-projeto/
├── .github/
│   ├── copilot-instructions.md        ← Regras globais de comportamento do Copilot
│   ├── prompts/
│   │   ├── 0-bootstrap.prompt.md      ← Comando /0-bootstrap
│   │   ├── 1-prd.prompt.md            ← Comando /1-prd
│   │   ├── 2-tech-spec.prompt.md      ← Comando /2-tech-spec
│   │   ├── 3-tasks.prompt.md          ← Comando /3-tasks
│   │   └── 4-execute.prompt.md        ← Comando /4-execute
│   ├── skills/
│   │   ├── code-review/SKILL.md       ← Skill de revisão de código
│   │   ├── debug/SKILL.md             ← Skill de depuração
│   │   ├── test-generation/SKILL.md   ← Skill de geração de testes
│   │   ├── refactor/SKILL.md          ← Skill de refatoração
│   │   └── docs-updater/SKILL.md      ← Skill de atualizador de documentação
│   └── instructions/
│       └── specs.instructions.md      ← Auto-aplicado ao editar specs/
├── specs/
│   └── <nome-da-funcionalidade>/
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
    └── workflow-guide.md              ← Guia detalhado de uso
```

## Guia Detalhado

Veja [docs/workflow-guide.md](docs/workflow-guide.md) para o guia de fluxo completo, incluindo resolução de problemas e customização.
