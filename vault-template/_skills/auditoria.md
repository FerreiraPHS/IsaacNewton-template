# Skill: Auditoria do vault

## Quando usar

Quando o usuário pedir "quais threads estão em aberto?", "o que está pendente?",
"faz uma auditoria do vault", "revisa as pendências" ou similar.

## Passos

1. Varrer todos os arquivos em `memory/` buscando por `- [ ]`.
2. Agrupar os open threads por área:
   - `memory/projects/` — por projeto
   - `memory/entities/` — por entidade
   - `memory/context/` — contexto e decisões
3. Para cada thread, classificar em:
   - **Aguardando externo** — depende de outra pessoa ou evento
   - **Ação própria** — o usuário precisa fazer algo
   - **Decisão pendente** — requer uma escolha
   - **Passivo** — lembrete sem urgência
4. Apresentar o resultado agrupado, com contagem total.
5. Perguntar ao usuário se quer resolver, descartar ou reclassificar
   algum item.

## Output esperado

Lista estruturada de open threads por área e tipo,
com contagem total e sugestão de priorização.

## Sinal de alerta

Reportar separadamente qualquer thread sem atualização há mais de 60 dias —
esses merecem uma decisão explícita: resolver, descartar (`[~]`) ou
registrar o bloqueio.
