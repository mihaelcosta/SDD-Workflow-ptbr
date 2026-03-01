---
applyTo: "specs/**"
---

# Instruções para Arquivos de Especificação

Ao trabalhar com arquivos no diretório `specs/`, siga estas regras:

## Estrutura
- Cada recurso tem sua própria pasta: `specs/<nome-do-recurso>/`
- Pastas de recursos contêm exatamente 3 arquivos: `prd.md`, `tech-spec.md`, `tasks.md`
- Nomes de recursos usam kebab-case: `autenticacao-usuario`, `fluxo-pagamento`, `modo-escuro`

## Regras de Edição
- **prd.md**: Modificado apenas por `/1-prd`. Uma vez aprovado, trate como somente leitura.
- **tech-spec.md**: Modificado apenas por `/2-tech-spec`. Uma vez aprovado, trate como somente leitura.
- **tasks.md**: Atualizado por `/3-tasks` (criação) e `/4-execute` (apenas atualizações de progresso).

## Formato
- Use tabelas Markdown para dados estruturados (requisitos, progresso, arquivos de contexto).
- Mantenha descrições concisas: 1-2 frases por item.
- Sempre inclua estimativas de tokens em relatórios.
- Use a convenção de emoji de status: ⬜ Pendente | 🔄 Em Progresso | ✅ Concluído | ❌ Bloqueado

## Eficiência de Tokens
- Nunca duplique conteúdo entre arquivos de especificação. Referencie por seção: "Veja seção 3 do PRD" em vez de copiar-colar.
- Seções de Arquivos de Contexto devem listar apenas o mínimo de arquivos necessários.
- Descrições de tarefas devem ser independentes sem exigir a especificação técnica completa.
