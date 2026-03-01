---
name: test-generation
description: Gere testes para código existente seguindo os padrões e convenções de testes do projeto. Use quando solicitado a escrever testes, adicionar cobertura de testes, ou criar testes unitários/integração.
---

Gere testes para código existente seguindo os padrões de testes estabelecidos do projeto.

## Instruções

1. Leia `docs/coding-standards.md` (seção de testes) se existir. Identifique o framework de teste e convenções.
2. Encontre testes existentes para código similar para entender padrões, nomenclatura, estrutura de arquivo e abordagem de mocking.
3. Leia o código alvo completamente. Identifique: API pública a testar, casos extremos, condições de erro, dependências a mockar.
4. Gere testes seguindo padrões existentes. Inclua: caminho feliz, casos extremos, tratamento de erros. Use nomes de testes descritivos.
5. Execute os testes para verificar que passam. Corrija qualquer problema.

## Regras

- Siga padrões e convenções de testes existentes exatamente.
- Teste comportamento, não detalhes de implementação.
- Mantenha testes focados e independentes.
- Use os padrões de mocking e assertion estabelecidos do projeto.
