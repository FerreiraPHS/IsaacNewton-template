# Skill: Fechar o dia

## Quando usar

Ao final de uma sessão de trabalho, quando o usuário pedir
"fecha o dia", "registra a sessão", "encerra o dia" ou similar.

## Passos

1. Perguntar ao usuário o que foi feito hoje, se ele não disse.
2. Identificar quais notas de `memory/` foram tocadas na sessão.
3. Para cada nota tocada:
   - Atualizar `atualizado:` no frontmatter para a data de hoje
   - Atualizar a seção "Verdade atual" se houve mudança de estado
   - Fechar open threads resolvidos (marcar com `[x]`)
   - Marcar threads descartados com `[~]` e nota explicativa
   - Adicionar novas entradas na Timeline
4. Criar `memory/sessions/AAAA-MM-DD.md` com:
   - O que aconteceu (resumo narrativo)
   - Decisões tomadas
   - Notas criadas ou atualizadas
   - Open threads novos que surgiram
5. Sugerir mensagem de commit no formato Conventional Commits.

## Output esperado

Nota de sessão criada + notas relevantes atualizadas + commit sugerido.

## Formato do commit sugerido

```
feat(sessao): registro de AAAA-MM-DD

- <resumo das principais mudanças>
```
