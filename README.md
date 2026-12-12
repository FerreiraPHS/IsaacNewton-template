# IsaacNewton Template

**O segundo cérebro do seu escritório contábil.**

Reúna documentos, decisões e pendências para que qualquer pessoa da equipe consiga retomar o trabalho e saber **o que já foi confirmado, onde está a fonte e qual é o próximo passo**. Use a IA que sua equipe já usa para ler, cruzar e preparar notas. A memória fica na pasta do escritório, não presa a um chat.

## O que você pode fazer

- **Transformar documentos em notas rastreáveis.** PDFs anexados, documentos acessados por conectores e tabelas de resumos entram pelo mesmo processo: registrar a origem, conferir o que a fonte sustenta e salvar a nota no lugar certo.
- **Fechar o dia sem repetir perguntas.** Cruze registros, decisões e pendências. Pergunte só o que ainda precisa de confirmação.
- **Retomar um fechamento contábil.** Use o checklist para separar conciliação, revisão técnica e aprovação. Balancete pronto não comprova aprovação nem entrega.
- **Passar um trabalho para outra pessoa.** A pasta de trabalho indica o objetivo, os arquivos de entrada, o resultado e o que falta conferir.

## Comece aqui

1. No GitHub, escolha **Code → Download ZIP**. Extraia e copie apenas `vault-template/` para uma pasta local ou sincronizada de acesso restrito.
2. Abra o [README da pasta](vault-template/README.md) e siga as instruções para a sua ferramenta. O Obsidian é opcional; para começar, não é preciso instalar plugins, rodar scripts ou usar Git.
3. Experimente com dados fictícios antes de usar material do escritório: [triagem de documentos](vault-template/examples/entrada-de-documentos/README.md), [fechamento diário](vault-template/examples/fechamento-diario/README.md), [fechamento contábil mensal](vault-template/examples/fechamento-mensal/README.md) ou [pasta de trabalho](vault-template/examples/pasta-de-trabalho/README.md).

## Use com a IA de sua escolha

O [AGENTS.md](vault-template/AGENTS.md) reúne as instruções da pasta. O [guia de uso](vault-template/README.md#usar-com-ia) explica como usar com Codex, Claude, Gemini ou um chat comum. Se a IA só puder ler, peça a nota em Markdown e salve você. Uma mensagem ou um anexo no chat não atualiza a pasta por conta própria.

**Teste já realizado:** em um chat novo do Codex, um PDF fictício anexado, um documento consultado pelo conector do GitHub e uma tabela CSV viraram três notas com as referências de origem. O relato de entrega na tabela não foi tratado como comprovante. [Ver validação](https://github.com/FerreiraPHS/IsaacNewton-template/pull/3).

O template organiza a memória do escritório. Não substitui o sistema contábil, a revisão profissional ou a aprovação de responsáveis. O conteúdo precisa estar acessível e legível na ferramenta escolhida.

## Onde guardar cada coisa

| Se você tem… | Use |
| --- | --- |
| Uma captura que ainda precisa de conferência | [Inbox](vault-template/inbox/README.md) |
| Um trabalho em andamento | [Projetos e pasta-modelo](vault-template/memory/projects/README.md) |
| Um fato ou decisão do dia | [Sessões](vault-template/memory/sessions/README.md) |
| Uma ação confirmada que ainda falta executar | [Pendências](vault-template/memory/pendencias.md) |
| Um procedimento que a equipe repete | [Rotinas](vault-template/memory/rotinas/README.md) |

Este repositório é público e contém somente estrutura e exemplos fictícios. Guarde informações reais do escritório em ambiente restrito e compartilhe com a IA apenas o necessário e autorizado. Arquivos de clientes, credenciais e documentos sigilosos não devem ser publicados aqui.

O desenho é inspirado no [ICM Architect](https://github.com/RinDig/icm-architect). O [guia original](docs/guia-original.md) foi preservado para referência histórica.
