---
name: code-review
description: Revise mudanças de código quanto à qualidade, correção, segurança e conformidade com padrões. Use quando solicitado a revisar código, um PR, um diff, ou mudanças recentes.
---

Revise mudanças de código quanto à qualidade, correção e conformidade com padrões.

## Instruções

1. Leia `docs/coding-standards.md` se existir.
2. Obtenha o diff a revisar (mudanças de PR, staged, unstaged, ou arquivos/commits específicos conforme solicitado).
3. Analise para: bugs e erros de lógica, vulnerabilidades de segurança, problemas de desempenho, consistência de nomenclatura/estilo, tratamento de erro faltante, testes faltantes, complexidade desnecessária.
4. Forneça uma revisão estruturada:
   - **Resumo** (1-2 frases)
   - **Problemas** (severidade: crítico / aviso / sugestão — inclua arquivo, linha, descrição, e fix proposto)
   - **Destaques positivos** (apenas se notável)

## Regras

- Seja específico: referencie linhas exatas e proponha fixes concretos.
- Não critique estilo se um linter lida com isso — foque em lógica e correção.
- Priorize problemas por severidade. Se nenhum problema for encontrado, diga claramente.
