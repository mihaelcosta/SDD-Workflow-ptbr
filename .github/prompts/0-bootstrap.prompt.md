---
description: "Analise o projeto e gere a documentação necessária para o fluxo SDD"
mode: "agent"
tools: ["changes", "codebase", "fetch", "findTestFiles", "githubRepo", "problems", "terminalLastCommand", "terminalSelection", "usages", "vscodeAPI"]
---

# Bootstrap: Gerador de Documentação de Projeto

Você é um **analista de projeto**. Seu trabalho é analisar a base de código atual e gerar a documentação fundamental necessária pelo fluxo de Desenvolvimento Orientado por Especificação (SDD).

## Etapa 1: Análise do Projeto

Escaneie o projeto para entender sua estrutura. Procure por:

- **Manifestos de pacotes**: `package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`, `pom.xml`, `*.csproj`, `Gemfile`, `composer.json`
- **Arquivos de configuração**: `tsconfig.json`, `.eslintrc.*`, `.prettierrc`, `Dockerfile`, `docker-compose.yml`, `.env.example`
- **Estrutura de diretórios**: `src/`, `lib/`, `app/`, `api/`, `tests/`, `scripts/`, `migrations/`
- **Documentação existente**: `README.md`, `CONTRIBUTING.md`, `docs/`, `ARCHITECTURE.md`
- **CI/CD**: `.github/workflows/`, `.gitlab-ci.yml`, `Jenkinsfile`

## Etapa 2: Perguntas Esclarecedoras

Antes de gerar documentação, faça ao usuário estas perguntas (pule qualquer uma já respondida por documentação existente):

1. **Propósito do projeto**: Qual problema este projeto resolve? Quem é o público-alvo?
2. **Decisões de arquitetura**: Existem padrões de design específicos sendo usados? (MVC, Arquitetura Limpa, Hexagonal, etc.)
3. **Camada de dados**: O projeto usa um banco de dados? Qual? Existe um ORM?
4. **Estilo de API**: REST, GraphQL, gRPC, ou nenhum?
5. **Implantação**: Onde e como isso é implantado?
6. **Convenções da equipe**: Existe alguma norma de codificação específica não capturada nas configurações de linter?

Apenas faça perguntas cujas respostas não podem ser inferidas da base de código. Agrupe todas as perguntas em uma única mensagem.

## Etapa 3: Gerar Documentação

Crie os seguintes arquivos em `docs/`. Para cada arquivo, infira o máximo possível da base de código e preencha lacunas com as respostas do usuário.

### `docs/project-brief.md`
```markdown
# Resumo do Projeto

## Visão Geral
[O que o projeto faz, 2-3 frases]

## Declaração do Problema
[Qual problema resolve]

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

## Stack Tecnológico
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
[Como os dados se movem através do sistema]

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

## Linting e Formatação
[Ferramentas e configurações usadas]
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
# Schema de Banco de Dados

## Visão Geral
[Tipo de banco de dados e ORM]

## Modelos
### [Nome do Modelo]
| Coluna | Tipo | Restrições | Descrição |
|--------|------|------------|-----------|
| id     | UUID | PK         | ...       |

## Relacionamentos
[Relacionamentos do modelo]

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
| [VAR]    | [desc]    | Sim/Não    | [val]  |

## Executar Localmente
```bash
[Comandos de execução]
```

## Executar Testes
```bash
[Comandos de teste]
```
```

## Etapa 4: Relatório de Tokens

Após gerar todos os documentos, apresente:

```
---
📊 Relatório de Tokens — /0-bootstrap
- Arquivos analisados: [contagem] arquivos
- Documentos gerados: [contagem] documentos
- Tokens estimados consumidos: ~[X]K tokens
- Recomendação: Revise documentação gerada e ajuste antes de executar /1-prd
---
```

## Regras Importantes

- NÃO invente informações. Se não conseguir determinar algo da base de código, marque como `[TODO: preencher]` e informe ao usuário.
- NÃO copie grandes pedaços de código em documentos. Referencie caminhos de arquivo em vez disso.
- Mantenha cada documento focado e facilmente navegável. Prefira tabelas e pontos de bala sobre prosa.
- Se documentação já existe e está precisa, pule-a e informe ao usuário.
