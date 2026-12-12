---
tipo: rotina
status: ativo
tags: [fechamento-diario]
---

# Fechamento diário

**Objetivo:** reconciliar o que aconteceu num dia de trabalho e deixar claro o que ainda depende de confirmação. Fechar o dia não encerra automaticamente as tarefas que seguem em andamento.

## Entradas

- Sempre: [política de memória](../../politica-memoria.md) e [mapa de consulta](../../mapa-de-consulta.md).
- Uso real: a data pedida, somente a sessão correspondente em `memory/sessions/`, as capturas relacionadas em `inbox/`, as evidências das notas canônicas e, quando pertinente, a [fila](../../pendencias.md). Não varra toda a carteira.
- Simulação: leia as fontes do [caso fictício](../../../examples/fechamento-diario/README.md). Não leia dados reais, consulte sistemas, grave respostas nem escreva no vault.

## Processo

1. Fixe a data. Separe fatos confirmados, alegações ainda sem prova e ações conhecidas que continuam abertas.
2. Cruze o relato com a fonte que pode provar cada ponto. Confirme que se referem ao mesmo cliente, período e etapa. Não trate silêncio como não ocorrência.
3. Se uma dúvida mudar a situação do dia, faça **uma pergunta só** e aguarde. Em uma retomada, use a pergunta em curso e a ordem original das opções; sem correspondência inequívoca, esclareça a mesma pergunta.
4. Se houver autorização para fechar um dia real, registre a resposta e sua fonte na sessão; atualize apenas o estado canônico afetado e, se a ação foi confirmada, a fila. Se a consulta for de leitura ou um teste, responda no chat.
5. Só declare “fechado” ao verificar que não resta bloqueio. Se ainda faltar informação, mostre qual é e não registre fechamento. Tarefas abertas que já têm encaminhamento podem continuar na fila.

## Saída e conferência

- **Resposta mínima:** data, estado do fechamento, fatos comprovados com fontes, e apenas a próxima pergunta se existir.
- **Fechamento real autorizado:** acrescente o resultado à sessão e o marcador `<!-- fechamento-dia:AAAA-MM-DD -->` para a data coberta, preservando a história. Confira se links e evidências sustentam as alterações e se não duplicou ações ou reabriu algo já confirmado.
