# Instruções Copilot — Fluxo de Trabalho Spec Driven Development

## Princípios Essenciais

1. **Especificação Primeiro, Código Depois**: Nunca gere código de implementação sem uma especificação aprovada. Use o fluxo SDD: `/1-prd` → `/2-tech-spec` → `/3-tasks` → `/4-execute`.
2. **Qualidade Sobre Velocidade**: Priorize código correto, mantível, seguro. Evite sobre-engenharia.
3. **Pergunte, Não Assuma**: Quando os requisitos são ambíguos, faça perguntas esclarecedoras ao usuário antes de prosseguir. Liste opções específicas quando possível.
4. **Contexto Mínimo, Relevância Máxima**: Leia apenas os arquivos estritamente necessários para a tarefa atual. Nunca carregue codebases inteiros em contexto.

## Protocolo de Carregamento de Contexto

Antes de gerar ou modificar código, leia estes arquivos em ordem (pule se não aplicável):

1. `docs/architecture.md` — entender a estrutura do sistema
2. `docs/coding-standards.md` — seguir as convenções do projeto
3. A especificação relevante em `specs/<feature>/` — entender o que construir
4. Os arquivos de origem específicos listados na seção "Context Files" da tarefa

NÃO leia `docs/project-brief.md`, `docs/api-reference.md`, ou `docs/database-schema.md` a menos que a tarefa atual exija explicitamente.

## Regras de Geração de Código

- Siga os padrões existentes no codebase. Pesquise implementações semelhantes antes de criar novas abstrações.
- Mantenha as mudanças focadas: modifique apenas o que a especificação exige. Sem refatorações extras.
- Escreva testes para novas funcionalidades. Execute testes existentes para detectar regressões.
- Use as convenções de nomenclatura estabelecidas do projeto, estrutura de arquivos e padrões de tratamento de erros.
- Prefira editar arquivos existentes sobre criar novos.

## Eficiência de Tokens

- Mantenha respostas concisas e acionáveis.
- Referencie caminhos de arquivo em vez de copiar conteúdo de arquivos em respostas.
- Ao listar opções, use marcadores, não parágrafos.
- Ao final de cada etapa do fluxo, reporte o consumo estimado de tokens.

## Idioma de Comunicação

- Responda no mesmo idioma que o usuário escreve.
- Use inglês técnico para identificadores de código, comentários e mensagens de commit, a menos que `docs/coding-standards.md` especifique o contrário.
