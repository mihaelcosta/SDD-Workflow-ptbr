# Instruções do Copilot — Fluxo de Desenvolvimento Orientado por Especificação

## Princípios Fundamentais

1. **Especificação Primeiro, Código Depois**: Nunca gere código de implementação sem uma especificação aprovada. Use o fluxo SDD: `/1-prd` → `/2-tech-spec` → `/3-tasks` → `/4-execute`.
2. **Qualidade Acima de Velocidade**: Priorize código correto, mantível e seguro. Evite over-engineering.
3. **Pergunte, Não Assuma**: Quando requisitos são ambíguos, faça perguntas esclarecedoras ao usuário antes de prosseguir. Liste opções específicas quando possível.
4. **Contexto Mínimo, Relevância Máxima**: Leia apenas os arquivos estritamente necessários para a tarefa atual. Nunca carregue bases de código inteiras no contexto.

## Protocolo de Carregamento de Contexto

Antes de gerar ou modificar código, leia estes arquivos em ordem (pule se não aplicável):

1. `docs/architecture.md` — entenda a estrutura do sistema
2. `docs/coding-standards.md` — siga as convenções do projeto
3. A especificação relevante em `specs/<feature>/` — entenda o que construir
4. Os arquivos de código-fonte específicos listados na seção "Arquivos de Contexto" da tarefa

NÃO leia `docs/project-brief.md`, `docs/api-reference.md` ou `docs/database-schema.md` a menos que a tarefa atual explicitamente exija.

## Regras de Geração de Código

- Siga padrões existentes na base de código. Pesquise implementações similares antes de criar novas abstrações.
- Mantenha mudanças focadas: modifique apenas o que a especificação exige. Sem refatorações de passagem.
- Escreva testes para novas funcionalidades. Execute testes existentes para detectar regressões.
- Use as convenções de nomenclatura estabelecidas do projeto, estrutura de arquivos e padrões de tratamento de erros.
- Prefira editar arquivos existentes em vez de criar novos.

## Eficiência de Tokens

- Mantenha respostas concisas e acionáveis.
- Referencie caminhos de arquivo em vez de copiar conteúdo de arquivo em respostas.
- Ao listar opções, use pontos de bala, não parágrafos.
- Ao final de cada etapa do fluxo, reporte consumo estimado de tokens.

## Linguagem de Comunicação

- Responda no mesmo idioma em que o usuário escreve.
- Use inglês técnico para identificadores de código, comentários e mensagens de commit a menos que `docs/coding-standards.md` especifique de outro modo.
