# Segundo cérebro do escritório

Use esta pasta como unidade de trabalho. Abra-a no Obsidian, num editor de texto ou direto no explorador de arquivos. Se o editor não abrir links, siga o nome da pasta pelo explorador. Não há inicialização obrigatória: para capturar uma ideia, basta criar um arquivo em `inbox/`.

| Pasta ou arquivo | Para quê |
| --- | --- |
| [`inbox/`](inbox/README.md) | Capturar rapidamente uma ideia, uma dúvida ou algo a conferir. |
| [`memory/projects/`](memory/projects/README.md) | Guardar o trabalho em andamento, com uma pasta por frente quando houver materiais ou saída. |
| [`memory/sessions/`](memory/sessions/README.md) | Registrar o que aconteceu ou foi decidido, sem repetir o estado dos projetos. |
| [`memory/pendencias.md`](memory/pendencias.md) | Consultar a fila única de ações confirmadas. |
| [`memory/rotinas/`](memory/rotinas/README.md) | Reusar procedimentos, como os fechamentos diário e mensal. |
| [`attachments/`](attachments/README.md) | Guardar arquivos de apoio não sensíveis, por referência. |

## Como usar no dia a dia

- **Uma nota resolve?** Escreva uma nota. **O trabalho tem insumos, uma saída e revisão?** Copie a [pasta-modelo](_templates/pasta-de-trabalho/README.md) para `memory/projects/` e dê um nome claro. O [exemplo fictício](examples/pasta-de-trabalho/README.md) mostra como outra pessoa retoma essa pasta.
- **Em equipe:** use uma única pasta de referência. Se escolher uma pasta sincronizada, mantenha os links relativos e não rode dois mecanismos de sincronização sobre a mesma cópia. Se surgirem versões concorrentes, preserve ambas até conferir as diferenças.
- **Limites:** não guarde segredos nem documentos sensíveis no template ou num compartilhamento aberto. Consulte a [política de memória](memory/politica-memoria.md); a sincronização não concede permissões.
- **Para orientar o trabalho:** use o [mapa de consulta](memory/mapa-de-consulta.md), o [perfil do escritório](memory/context/perfil.md) e as [preferências](memory/context/preferencias.md) conforme precisar. Para um agente, abra o [AGENTS.md](AGENTS.md).

## Usar com IA

As regras ficam em um só lugar: [`AGENTS.md`](AGENTS.md). Use a IA que sua equipe já usa e compartilhe só os arquivos necessários e autorizados.

| Onde você usa IA | Como começar |
| --- | --- |
| **Codex** | Abra esta pasta como projeto. `AGENTS.md` é o ponto de entrada. |
| **Claude** | No Claude Code, abra esta pasta: [`CLAUDE.md`](CLAUDE.md) importa o `AGENTS.md`. No chat do Claude, use a linha de chat comum. |
| **Gemini** | No Gemini CLI, abra esta pasta: [`GEMINI.md`](GEMINI.md) importa o `AGENTS.md`. No chat do Gemini, use a linha de chat comum. |
| **Chat comum** | Anexe ou cole o `AGENTS.md` e entregue as fontes e guias que a tarefa pedir. Os caminhos citados na nota não dão acesso aos arquivos: anexe os arquivos pertinentes ou autorize um conector. Sem escrita na pasta, peça a nota em Markdown e salve você. |

Se a ferramenta não carregar as regras automaticamente, peça que leia o `AGENTS.md` antes de começar. Permitir consulta não autoriza gravar na pasta, alterar sistemas ou enviar documentos. Ver [Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [Claude Code](https://code.claude.com/docs/en/memory) e [Gemini CLI](https://geminicli.com/docs/cli/gemini-md/).

## Como entram os documentos

PDF, DOCX, texto, planilha, captura de tela, transcrição e outros materiais podem servir de fonte **quando a ferramenta consegue acessá-los e ler o trecho necessário**. O template não precisa de um formato único na entrada; a saída para a memória é uma nota em Markdown com referência ao original.

- **Anexo no chat:** envie o arquivo ou cole o trecho autorizado. Peça que a IA identifique o nome do arquivo e a página ou seção usada.
- **Conector:** indique a fonte e o recorte, por exemplo uma pasta, documento ou período. A IA usa somente o que conseguiu abrir. Se faltar acesso, peça uma exportação ou trecho em vez de presumir o conteúdo.
- **Tabela de resumos:** use uma linha por conversa, de preferência com ID, data, assunto, resumo e referência à conversa original. Uma linha prova o que está registrado nela, não que a ação relatada aconteceu.
- **Formato indisponível ou ilegível:** forneça uma versão em texto, CSV, transcrição ou OCR autorizado, conforme o caso. Indique que é uma conversão e confira trechos e números relevantes. Sem conteúdo verificável, registre a lacuna, não o suposto fato.

O caminho é sempre: **fonte → captura no [inbox](inbox/README.md) → conferência → nota no lugar certo**. Preserve a origem e separe fatos apoiados pela fonte, relatos e dúvidas. Só escreva com autorização. O [exemplo fictício de triagem](examples/entrada-de-documentos/README.md) mostra três canais chegando ao mesmo registro.
