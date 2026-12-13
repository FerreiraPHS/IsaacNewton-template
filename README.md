# Fio Contábil

**O segundo cérebro do seu escritório contábil.**

Quando alguém pergunta “isso já foi entregue?”, a equipe não precisa procurar a resposta em vários chats, pastas e planilhas. Com o Fio Contábil, organize **o que aconteceu, onde está a fonte e qual é o próximo passo** numa pasta que toda a equipe autorizada consegue consultar.

[Abrir o guia de instalação](#comece-em-três-passos) · [Experimentar com dados fictícios](vault-template/examples/entrada-de-documentos/README.md)

## O que muda no dia a dia

- **Retome um trabalho de onde ele parou.** Abra a nota da frente e veja o que já foi feito, o arquivo que importa e quem precisa revisar.
- **Feche o dia com menos perguntas.** Cruze decisões, registros e pendências. Pergunte só o que ainda precisa de confirmação.
- **Acompanhe o fechamento contábil.** O checklist separa conciliação, revisão técnica e aprovação. Um balancete preparado não vira entrega por engano.
- **Dê contexto à IA sem depender de um fornecedor.** PDFs, documentos consultados por conectores e tabelas de resumos podem virar notas com a fonte registrada. A memória fica na pasta do escritório, não num chat.

**Na prática:** um PDF registra que o relatório foi preparado. O registro consultado pelo conector confirma a revisão. A tabela traz a frase “tudo entregue”, mas não traz comprovante. O resultado é uma memória que preserva os três registros **sem dar baixa na entrega por inferência**. Esse caso foi testado em um chat novo do Codex. [Ver o teste](https://github.com/FerreiraPHS/IsaacNewton-template/pull/3).

## Comece em três passos

1. **Baixe a pasta.** No GitHub, escolha **Code → Download ZIP**. Extraia e copie apenas `vault-template/` para uma pasta local ou sincronizada com acesso restrito.
2. **Abra o [README da pasta](vault-template/README.md).** Você pode usar o Obsidian, um editor ou o explorador de arquivos. Não precisa instalar plugin, rodar script ou usar Git.
3. **Escolha sua IA e experimente.** Mostre o [AGENTS.md](vault-template/AGENTS.md) e os arquivos do exemplo. O [guia de uso com IA](vault-template/README.md#usar-com-ia) mostra o caminho para Codex, Claude, Gemini e chats comuns.

> **Primeiro pedido para testar:** “Leia as fontes do exemplo, separe o que foi confirmado do que ainda precisa de evidência e proponha uma nota em Markdown com os links de origem. Não altere arquivos nem execute ações externas.”

Sem acesso de escrita, a IA entrega a nota para você salvar. Anexar um documento ao chat não grava automaticamente na pasta. A IA só consegue trabalhar com o conteúdo que tem autorização e consegue ler.

## Reaproveite o jeito de trabalhar da equipe

Quando uma tarefa começar a se repetir com a IA, guarde as instruções em [`_skills/`](vault-template/_skills/). Comece com uma nota curta: quando usar, o que ler, o que entregar e como conferir. Se a rotina também for usada por pessoas, mantenha o procedimento em [`memory/rotinas/`](vault-template/memory/rotinas/README.md) e aponte para ele, sem copiar as regras.

Esses arquivos são Markdown: podem ser lidos ou anexados em qualquer chat que aceite o conteúdo. A pasta não instala skills automaticamente na sua ferramenta de IA.

## Escolha por onde experimentar

| Quero… | Abra este exemplo |
| --- | --- |
| Transformar um anexo, um documento e uma tabela em notas com fonte | [Triagem de documentos](vault-template/examples/entrada-de-documentos/README.md) |
| Saber o que falta confirmar hoje | [Fechamento diário](vault-template/examples/fechamento-diario/README.md) |
| Revisar um fechamento mensal com IA | [Skill de revisão](vault-template/_skills/revisar-fechamento-mensal/SKILL.md) · [Exercício fictício](vault-template/examples/fechamento-mensal/README.md) |
| Passar um trabalho adiante sem explicar tudo de novo | [Pasta de trabalho](vault-template/examples/pasta-de-trabalho/README.md) |

O Fio Contábil guarda a memória do trabalho. Não substitui o sistema contábil, a revisão profissional ou a aprovação de quem responde pela entrega. Este repositório é público e só contém modelos e dados fictícios. Mantenha os registros reais em ambiente restrito e compartilhe com a IA apenas o necessário e autorizado.

O repositório técnico conserva o nome `IsaacNewton-template`. O [guia original](docs/guia-original.md) fica disponível como referência histórica.
