# Skill: Processar o inbox

## Quando usar

Quando o usuário pedir "processa o inbox", "organiza as capturas",
"limpa o inbox" ou similar.

## Passos

1. Listar todos os arquivos em `inbox/` com data de criação.
2. Para cada item, apresentar o título e perguntar ao usuário
   o que fazer — ou inferir a partir do conteúdo se for óbvio.
3. Para cada item, uma decisão:

| Situação | Ação |
|---|---|
| Virou projeto real | Criar `memory/projects/<projeto>/README.md`, deletar do inbox |
| É uma decisão tomada | Criar `memory/context/decisoes/AAAA-MM-DD-<slug>.md`, deletar do inbox |
| É informação sobre entidade existente | Incorporar na nota da entidade, deletar do inbox |
| Era irrelevante | Deletar sem culpa |
| Ainda sem destino claro | Deixar no inbox, anotar por quê |

4. Ao final, reportar quantos itens foram processados e quantos restaram.
5. Sugerir commit se houver mudanças.

## Output esperado

Inbox reduzido + novas notas criadas onde aplicável + commit sugerido.

## Regra importante

Nunca mova um item do inbox para `memory/` sem confirmar com o usuário
se o conteúdo está correto e o destino faz sentido.
