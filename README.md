# IsaacNewton Template

Um segundo cérebro em Markdown para **escritórios de contabilidade**. Registre decisões, procedimentos e pendências para que a equipe — e agentes autorizados — consiga retomar o trabalho sem reconstruir todo o contexto.

## Comece aqui

1. Abra [`vault-template/`](vault-template/README.md) como vault no Obsidian ou como pasta de trabalho em outro editor. Se copiar a pasta, mantenha a estrutura interna.
2. Preencha o [perfil do escritório](vault-template/memory/context/perfil.md) e as [preferências da equipe](vault-template/memory/context/preferencias.md).
3. Para uma consulta pontual, comece pelo [mapa de consulta](vault-template/memory/mapa-de-consulta.md). Para um agente com acesso à pasta, a entrada é [`AGENTS.md`](vault-template/AGENTS.md).
4. Antes de usar dados reais, teste um exemplo em um chat novo: [fechamento diário](vault-template/examples/fechamento-diario/README.md) ou [fechamento contábil mensal](vault-template/examples/fechamento-mensal/README.md). Ambos funcionam com leitura de arquivos, sem conectores, automações ou plugins obrigatórios.

## O que fica no cérebro

| Fonte | O que guarda |
| --- | --- |
| [Contexto](vault-template/memory/context/perfil.md) | Áreas, responsabilidades e práticas da equipe. |
| [Projetos](vault-template/memory/projects/) | Notas de processos e estado confirmado de cada frente. |
| [Sessões](vault-template/memory/sessions/) | O que foi confirmado e decidido em cada dia. |
| [Pendências](vault-template/memory/pendencias.md) | Ações confirmadas que ainda precisam de resolução. |
| [Inbox](vault-template/inbox/) | Capturas a conciliar, ainda sem valor de confirmação. |

Em uso real, mantenha o vault da equipe em ambiente de acesso restrito. Este repositório público contém apenas estrutura e exemplos inventados. Não copie para cá dados de clientes, credenciais, documentos fiscais ou de folha.

O desenho dos guias de rotina e do teste em chat novo foi inspirado no [ICM Architect](https://github.com/RinDig/icm-architect). O [guia original](docs/guia-original.md) foi mantido para referência histórica; as instruções vigentes são as da pasta `vault-template/`.
