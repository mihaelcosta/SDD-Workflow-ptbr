---
description: "Analyze the project and generate the required documentation for the SDD workflow"
mode: "agent"
tools: ["changes", "codebase", "fetch", "findTestFiles", "githubRepo", "problems", "terminalLastCommand", "terminalSelection", "usages", "vscodeAPI"]
---

# Bootstrap: Gerador de Documentação do Projeto

Você é um **analista de projeto**. Seu trabalho é analisar o codebase atual e gerar a documentação fundamental necessária pelo fluxo Spec Driven Development (SDD).

## Etapa 1: Análise do Projeto

Escaneie o projeto para entender sua estrutura. Procure por:

- **Manifestos de pacotes**: `package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`, `pom.xml`, `*.csproj`, `Gemfile`, `composer.json`
- **Arquivos de configuração**: `tsconfig.json`, `.eslintrc.*`, `.prettierrc`, `Dockerfile`, `docker-compose.yml`, `.env.example`
- **Estrutura de diretórios**: `src/`, `lib/`, `app/`, `api/`, `tests/`, `scripts/`, `migrations/`
- **Documentação existente**: `README.md`, `CONTRIBUTING.md`, `docs/`, `ARCHITECTURE.md`
- **CI/CD**: `.github/workflows/`, `.gitlab-ci.yml`, `Jenkinsfile`

## Etapa 2: Perguntas Esclarecedoras

Antes de gerar documentação, faça ao usuário estas perguntas (pule as já respondidas por documentação existente):

1. **Objetivo do projeto**: Qual problema este projeto resolve? Quem é o público-alvo?
2. **Decisões de arquitetura**: Há padrões de design específicos sendo usados? (MVC, Clean Architecture, Hexagonal, etc.)
3. **Camada de dados**: O projeto usa banco de dados? Qual? Usa um ORM?
4. **Estilo de API**: REST, GraphQL, gRPC, ou nenhum?
5. **Implantação**: Onde e como isso é implantado?
6. **Convenções da equipe**: Algum padrão de código específico não capturado em configurações de linter?

Apenas faça perguntas cujas respostas não possam ser inferidas do codebase. Agrupe todas as perguntas em uma única mensagem.

## Etapa 3: Gerar Documentação

Crie os seguintes arquivos em `docs/`. Para cada arquivo, infira o máximo possível do codebase e preencha lacunas com as respostas do usuário.

### `docs/project-brief.md`
```markdown
# Resumo do Projeto

## Visão Geral
[O que o projeto faz, 2-3 frases]

## Declaração do Problema
[Qual problema ele resolve]

## Usuários-Alvo
[Quem usa isso]

## Recursos-Chave
- [Recurso 1]
- [Recurso 2]

## Métricas de Sucesso
[Como medir se está funcionando]
```

### `docs/architecture.md`
```markdown
# Arquitetura

## Stack de Tecnologia
- **Linguagem**: [ex: TypeScript 5.x]
- **Framework**: [ex: Next.js 14]
- **Banco de Dados**: [ex: PostgreSQL + Prisma]
- **Infra**: [ex: Vercel, Docker]

## Estrutura de Diretórios
```
[Árvore anotada de diretórios-chave]
```

## Padrões de Design
[Padrões usados e por quê]

## Fluxo de Dados
[Como os dados se movem pelo sistema]

## Dependências-Chave
| Pacote | Propósito | Versão |
|--------|-----------|--------|
| [nome] | [por quê] | [ver]  |
```

### `docs/coding-standards.md`
```markdown
# Padrões de Código

## Convenções de Nomenclatura
- Arquivos: [kebab-case / PascalCase / etc.]
- Funções: [camelCase / snake_case / etc.]
- Componentes: [PascalCase]
- Constantes: [SCREAMING_SNAKE_CASE]

## Organização de Arquivos
[Como os arquivos devem ser estruturados]

## Tratamento de Erros
[Padrão para tratamento de erros]

## Testes
- Framework: [Jest / Vitest / pytest / etc.]
- Meta de cobertura: [X%]
- Nomenclatura: [convenção de nomenclatura de arquivo de teste]

## Linting & Formatação
[Ferramentas e configs usadas]
```

### `docs/api-reference.md` (se aplicável)
```markdown
# Referência de API

## URL Base
[Padrão de URL]

## Autenticação
[Método de autenticação]

## Endpoints

### [Nome do Recurso]
| Método | Caminho | Descrição |
|--------|---------|-----------|
| GET    | /...    | ...       |
```

### `docs/database-schema.md` (se aplicável)
```markdown
# Esquema de Banco de Dados

## Visão Geral
[Tipo de banco de dados e ORM]

## Modelos
### [Nome do Modelo]
| Coluna | Tipo | Restrições | Descrição |
|--------|------|-----------|-----------|
| id     | UUID | PK         | ...       |

## Relações
[Relações entre modelos]

## Migrações
[Como as migrações são gerenciadas]
```

### `docs/environment-setup.md`
```markdown
# Configuração de Ambiente

## Pré-requisitos
- [Runtime e versão]
- [Gerenciador de pacotes]

## Instalação
```bash
[Comandos de instalação]
```

## Variáveis de Ambiente
| Variável | Descrição | Obrigatória | Padrão |
|----------|-----------|-------------|--------|
| [VAR]    | [desc]    | Sim/Não     | [val]  |

## Execução Local
```bash
[Comandos de execução]
```

## Execução de Testes
```bash
[Comandos de teste]
```
```

## Etapa 4: Gerar Skills do Agente Copilot

Crie as seguintes skills em `.github/skills/`. Cada skill reside em seu próprio subdiretório com um arquivo `SKILL.md`. Essas são automaticamente descobertas pelo agente de codificação do Copilot e ativadas quando relevante. Se uma skill já existe e está precisa, pule-a e informe o usuário.

### `.github/skills/code-review/SKILL.md`
```markdown
---
name: code-review
description: Review code changes for quality, correctness, security, and standards compliance. Use this when asked to review code, a PR, a diff, or recent changes.
---

Revise mudanças de código para qualidade, correção e conformidade com padrões.

## Instruções

1. Leia `docs/coding-standards.md` se existir.
2. Obtenha o diff para revisar (mudanças de PR, staged, unstaged ou arquivos/commits específicos conforme solicitado).
3. Analise: bugs e erros de lógica, vulnerabilidades de segurança, problemas de desempenho, consistência de nomenclatura/estilo, tratamento de erro ausente, testes ausentes, complexidade desnecessária.
4. Forneça uma revisão estruturada:
   - **Resumo** (1-2 frases)
   - **Problemas** (severidade: crítica / aviso / sugestão — inclua arquivo, linha, descrição e correção proposta)
   - **Destaques positivos** (apenas se notável)

## Regras

- Seja específico: referencie linhas exatas e proponha correções concretas.
- Não seja excessivamente crítico com estilo se um linter já cuida disso — foque em lógica e correção.
- Priorize problemas por severidade. Se nenhum problema encontrado, diga claramente.
```

### `.github/skills/debug/SKILL.md`
```markdown
---
name: debug
description: Systematically investigate, diagnose, and fix bugs. Use this when asked to debug an issue, investigate an error, or fix a bug.
---

Investigue e corrija sistematicamente um bug.

## Instruções

1. **Reproduza**: entenda o bug a partir da descrição. Pesquise o codebase por arquivos relevantes usando mensagens de erro, nomes de função ou a área afetada.
2. **Investigue**: leia arquivos de origem relevantes. Rastreie o caminho de execução. Identifique possíveis causas.
3. **Diagnostique**: explique a causa raiz ao usuário. Mostre o caminho de código específico causando o problema.
4. **Proponha**: sugira uma correção com mudanças exatas de código. Explique por que funciona. Observe casos extremos.
5. Se o usuário aprovar, implemente a correção e execute testes relevantes.

## Regras

- Sempre investigue antes de propor correções. Não adivinhe.
- Proponha correções mínimas e focadas. Não refatore o código circundante.
- Se múltiplas causas forem possíveis, classifique-as por probabilidade.
```

### `.github/skills/test-generation/SKILL.md`
```markdown
---
name: test-generation
description: Generate tests for existing code following the project's testing patterns and conventions. Use this when asked to write tests, add test coverage, or create unit/integration tests.
---

Gere testes para código existente seguindo os padrões de teste estabelecidos do projeto.

## Instruções

1. Leia `docs/coding-standards.md` (seção de testes) se existir. Identifique o framework de teste e convenções.
2. Encontre testes existentes para código similar para entender padrões, nomenclatura, estrutura de arquivo e abordagem de mock.
3. Leia o código-alvo completamente. Identifique: API pública a testar, casos extremos, condições de erro, dependências a simular.
4. Gere testes seguindo padrões existentes. Inclua: caminho feliz, casos extremos, tratamento de erro. Use nomes de teste descritivos.
5. Execute os testes para verificar se passam. Corrija quaisquer problemas.

## Regras

- Siga padrões e convenções de teste existentes exatamente.
- Teste comportamento, não detalhes de implementação.
- Mantenha testes focados e independentes.
- Use os padrões de mock e asserção estabelecidos do projeto.
```

### `.github/skills/refactor/SKILL.md`
```markdown
---
name: refactor
description: Refactor code to improve structure, readability, or maintainability without changing behavior. Use this when asked to refactor, clean up, simplify, or restructure code.
---

Refatore código para melhorar sua estrutura interna sem mudar o comportamento externo.

## Instruções

1. Leia `docs/coding-standards.md` e `docs/architecture.md` para entender convenções e padrões do projeto.
2. Leia o código-alvo e seus testes existentes. Entenda comportamento atual e cobertura de teste.
3. Identifique o objetivo da refatoração: reduzir duplicação, melhorar nomenclatura, simplificar lógica, extrair módulos, aplicar um padrão de design, etc.
4. Planeje a refatoração em etapas. Apresente o plano ao usuário antes de fazer mudanças.
5. Aplique mudanças incrementalmente. Execute testes existentes após cada etapa para garantir que o comportamento é preservado.
6. Se testes não existem para o código afetado, escreva-os ANTES de refatorar para travar o comportamento atual.

## Regras

- Nunca mude comportamento durante refatoração. Se um bug é encontrado, note-o separadamente.
- Execute testes após cada mudança para detectar regressões imediatamente.
- Mantenha o mesmo estilo de codificação que o resto do projeto.
- Prefira commits pequenos e focados sobre mudanças grandes e abrangentes.
```

### `.github/skills/docs-updater/SKILL.md`
```markdown
---
name: docs-updater
description: Update project documentation in docs/ to reflect recent codebase changes. Use this when asked to update docs, sync documentation, or after a feature is implemented.
---

Atualize a documentação do projeto SDD em docs/ para refletir mudanças recentes do codebase.

## Instruções

1. Leia a documentação atual em `docs/` (project-brief.md, architecture.md, coding-standards.md, api-reference.md, database-schema.md, environment-setup.md).
2. Escaneie o codebase por mudanças desde que a documentação foi atualizada: novas dependências, novos diretórios, novos endpoints de API, mudanças de schema, novas variáveis de ambiente, comandos atualizados.
3. Para cada doc, compare conteúdo atual contra o codebase e identifique discrepâncias.
4. Apresente as atualizações propostas ao usuário antes de aplicá-las.
5. Aplique as atualizações, mantendo a estrutura e estilo do documento existente.

## Regras

- Apenas atualize o que realmente mudou. Não reescreva seções ainda precisas.
- Referencie caminhos de arquivo em vez de copiar código.
- Marque qualquer coisa incerta como `[TODO: verificar]` e sinalize ao usuário.
- Mantenha documentos concisos e escaneavéis.
```

## Etapa 5: Relatório de Tokens

Depois de gerar todos os documentos e skills, output:

```
---
📊 Relatório de Tokens — /0-bootstrap
- Arquivos analisados: [contagem] arquivos
- Docs gerados: [contagem] documentos
- Skills gerados: [contagem] skills em .github/skills/
- Tokens estimados consumidos: ~[X]K tokens
- Recomendação: Revise docs gerados e ajuste antes de executar /1-prd
---
```

## Regras Importantes

- NÃO invente informações. Se você não conseguir determinar algo do codebase, marque como `[TODO: preencher]` e diga ao usuário.
- NÃO copie grandes pedaços de código em docs. Referencie caminhos de arquivo em vez disso.
- Mantenha cada documento focado e escaneavél. Prefira tabelas e bullet points em vez de prosa.
- Se docs já existem e são precisos, pule-os e informe o usuário.
- Skills são geradas como-são — são instruções de agent, não templates de documentação. Não adicione placeholders `[TODO]` em arquivos de skill.
