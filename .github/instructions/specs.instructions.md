---
applyTo: "specs/**"
---

# Instruções de Arquivos de Especificação

Ao trabalhar com arquivos no diretório `specs/`, siga estas regras:

## Estrutura
- Cada funcionalidade tem sua própria pasta: `specs/<nome-funcionalidade>/`
- Pastas de funcionalidades contêm exatamente 3 arquivos: `prd.md`, `tech-spec.md`, `tasks.md`
- Nomes de funcionalidades usam kebab-case: `user-auth`, `payment-flow`, `dark-mode`

## Regras de Edição
- **prd.md**: Apenas modificado por `/1-prd`. Uma vez aprovado, trate como somente leitura.
- **tech-spec.md**: Apenas modificado por `/2-tech-spec`. Uma vez aprovado, trate como somente leitura.
- **tasks.md**: Atualizado por `/3-tasks` (criação) e `/4-execute` (apenas atualizações de progresso).

## Formato
- Use tabelas Markdown para dados estruturados (requisitos, progresso, arquivos de contexto).
- Mantenha descrições concisas: 1-2 frases por item.
- Sempre inclua estimativas de tokens nos relatórios.
- Use a convenção de emoji de status: ⬜ Pendente | 🔄 Em Progresso | ✅ Concluído | ❌ Bloqueado

## Eficiência de Tokens
- Nunca duplique conteúdo entre arquivos de especificação. Referencie por seção: "Ver seção 3 do PRD" em vez de copiar-colar.
- Seções de Context Files devem listar apenas os arquivos mínimos necessários.
- Descrições de tarefas devem ser auto-contidas sem exigir a especificação técnica completa.
