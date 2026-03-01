---
name: docs-updater
description: Atualize a documentação do projeto em docs/ para refletir mudanças recentes na base de código. Use quando solicitado a atualizar documentos, sincronizar documentação, ou após um recurso ser implementado.
---

Atualize a documentação do projeto SDD para refletir o estado atual da base de código.

## Instruções

1. Leia a documentação atual em `docs/` (project-brief.md, architecture.md, coding-standards.md, api-reference.md, database-schema.md, environment-setup.md).
2. Escaneie a base de código para mudanças desde que a documentação foi atualizada pela última vez: novas dependências, novos diretórios, novos endpoints de API, mudanças de schema, novas variáveis de ambiente, comandos atualizados.
3. Para cada documento, compare o conteúdo atual contra a base de código e identifique discrepâncias.
4. Apresente as atualizações propostas ao usuário antes de aplicá-las.
5. Aplique as atualizações, mantendo a estrutura e estilo existentes do documento.

## Regras

- Apenas atualize o que realmente mudou. Não reescreva seções que ainda estão precisas.
- Referencie caminhos de arquivo em vez de copiar código.
- Marque qualquer coisa incerta como `[TODO: verificar]` e sinalize ao usuário.
- Mantenha documentos concisos e fáceis de navegar.
