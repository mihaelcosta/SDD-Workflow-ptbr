---
name: refactor
description: Refatore código para melhorar estrutura, legibilidade ou manutenibilidade sem alterar comportamento. Use quando solicitado a refatorar, limpar, simplificar ou reestruturar código.
---

Refatore código para melhorar sua estrutura interna sem alterar comportamento externo.

## Instruções

1. Leia `docs/coding-standards.md` e `docs/architecture.md` para entender convenções e padrões do projeto.
2. Leia o código alvo e seus testes existentes. Entenda comportamento atual e cobertura de testes.
3. Identifique o objetivo da refatoração: reduzir duplicação, melhorar nomenclatura, simplificar lógica, extrair módulos, aplicar um padrão de design, etc.
4. Planeje a refatoração em etapas. Apresente o plano ao usuário antes de fazer mudanças.
5. Aplique mudanças incrementalmente. Execute testes existentes após cada etapa para garantir que o comportamento é preservado.
6. Se testes não existem para o código afetado, escreva-os ANTES da refatoração para travar o comportamento atual.

## Regras

- Nunca altere comportamento durante refatoração. Se um bug for encontrado, anote separadamente.
- Execute testes após cada mudança para detectar regressões imediatamente.
- Mantenha o mesmo estilo de código do resto do projeto.
- Prefira commits pequenos e focados sobre mudanças grandes e abrangentes.
