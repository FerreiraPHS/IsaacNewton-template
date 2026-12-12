# IsaacNewton Template
## Um protocolo de segundo cérebro para humanos e agentes de IA

> *"A memória não é o que você lembra. É o que você registrou."*

---

## Índice

- [Parte 0 — Por que isso existe](#parte-0--por-que-isso-existe)
- [Parte 1 — Filosofia](#parte-1--filosofia)
- [Parte 2 — Arquitetura de alto nível](#parte-2--arquitetura-de-alto-nível)
- [Parte 3 — Instalação e configuração do Obsidian](#parte-3--instalação-e-configuração-do-obsidian)
- [Parte 4 — Repositório no GitHub](#parte-4--repositório-no-github)
- [Parte 5 — Estrutura canônica da memória](#parte-5--estrutura-canônica-da-memória)
- [Parte 6 — O protocolo para LLMs (CLAUDE.md)](#parte-6--o-protocolo-para-llms-claudemd)
- [Parte 7 — Padrões avançados](#parte-7--padrões-avançados)
- [Parte 8 — Hábitos e manutenção](#parte-8--hábitos-e-manutenção)

---

## Parte 0 — Por que isso existe

Existe um problema que ninguém nomeia direito: **você não consegue pensar com clareza dentro de uma janela de chat.**

Não é culpa do modelo. É estrutural. Um agente de IA começa cada conversa do zero. Ele não sabe quem você é. Não sabe o que você decidiu semana passada. Não sabe que aquele projeto foi arquivado, que o cliente sumiu, que você mudou de stack. Cada sessão é uma amnésia completa. Você passa os primeiros minutos de toda conversa recontextualizando uma máquina que poderia ser, em teoria, sua extensão de pensamento.

O problema do lado humano não é muito diferente. Você lembra vagamente que decidiu algo, mas não lembra por quê. O raciocínio se perdeu. O contexto que era óbvio em maio é nebuloso em outubro. Você redesenha soluções que já projetou. Você reabre discussões que já fechou.

**Este documento é a resposta para os dois problemas.**

O IsaacNewton Template é um sistema de memória externalizada construído sobre três pilares simples:

1. **Texto plano** — legível por humanos e por máquinas, sem dependência de plataforma
2. **Git** — histórico imutável, rastreabilidade total, backup automático
3. **Protocolo** — regras claras de onde guardar o quê, para que qualquer agente (humano ou LLM) saiba navegar o sistema sem ser treinado nele toda vez

A ideia não é nova. Niklas Luhmann construiu seu *Zettelkasten* com fichas de papel e produziu mais de 70 livros. Tiago Forte popularizou o conceito de *Building a Second Brain* para a era digital. O que este documento adiciona é a camada que faltava: **tornar o sistema nativamente legível por LLMs**, de forma que um agente de IA possa atuar como extensão real de memória e pensamento — não como um chatbot genérico que esquece tudo.

### O que você vai construir

Ao seguir este guia, você terá:

- Um vault Obsidian estruturado e versionado no GitHub
- Uma hierarquia de memória que separa contexto pessoal, projetos ativos, entidades e histórico de sessões
- Um arquivo de protocolo (`CLAUDE.md`) que instrui qualquer LLM a operar dentro do seu sistema — lendo antes de responder, escrevendo com disciplina, nunca inventando
- Hábitos mínimos que mantêm o sistema vivo sem se tornar um fardo

### Para quem é este guia

Para qualquer pessoa que usa — ou quer usar — agentes de IA como parte real do seu fluxo de trabalho. Fundadores, consultores, engenheiros, educadores, pesquisadores. Se você conversa com LLMs com frequência e sente que está repetindo contexto toda hora, este sistema foi feito para você.

Não é necessário saber programar. É necessário saber escrever.

### Uma nota sobre o nome

O sistema descrito aqui se chama **IsaacNewton** — o nome do vault original do autor, dado em referência ao caderno de notas que Newton mantinha com a mesma obsessão que aplicava às suas teorias. O template é genérico. O nome é uma lembrança de que grandes pensadores sempre tiveram sistemas externos de memória. A diferença hoje é que o seu sistema também pode pensar com você.

---

*Continue para [Parte 1 — Filosofia](#parte-1--filosofia)*

---

## Parte 1 — Filosofia

Antes de instalar qualquer coisa, você precisa entender por que o sistema funciona. Sem isso, você vai construir mais uma pasta de notas que abandona em três semanas.

### 1.1 O problema real não é organização. É recuperação.

A maioria das pessoas que "tenta ter um segundo cérebro" falha pelo mesmo motivo: confunde **capturar** com **pensar**. Criam um sistema lindo de pastas, salvam tudo, e nunca mais encontram nada de forma útil.

O objetivo de um segundo cérebro não é guardar informação. É **recuperar contexto no momento certo** — seja você abrindo o Obsidian depois de três semanas, seja um agente de IA iniciando uma nova sessão com você.

Tudo no design deste sistema foi feito em função dessa pergunta: *quando alguém (humano ou máquina) precisar de contexto sobre X, onde vai procurar e o que vai encontrar?*

### 1.2 Por que texto plano

Você já perdeu acesso a algo importante porque a plataforma mudou, fechou, ou simplesmente decidiu redesenhar a exportação? Evernote, Bear, Notion, Google Keep — todos têm uma coisa em comum: seus dados são reféns deles.

Texto plano em Markdown não tem dono. Um arquivo `.md` abre em qualquer editor, em qualquer sistema operacional, agora e daqui a vinte anos. É legível por humanos sem nenhuma ferramenta. É legível por LLMs sem nenhum parser especial. É versionável com Git sem nenhum plugin mágico.

A regra de ouro deste sistema: **se não puder ser lido como texto bruto, não entra na memória principal.**

PDFs, imagens, contratos — esses entram como anexos referenciados, nunca como fonte primária de verdade.

### 1.3 Por que Git

Git não é só backup. Git é **linha do tempo com intenção**.

Quando você faz um commit com a mensagem `feat(decisao): adotar Obsidian como segundo cérebro`, você está registrando não só o que mudou, mas *por que* mudou, *quando* mudou e *o que existia antes*. Isso é radicalmente diferente de um arquivo salvo numa nuvem qualquer que sobrescreve versões silenciosamente.

Três propriedades do Git que importam aqui:

1. **Imutabilidade do histórico** — você nunca perde o que foi, mesmo que edite o que é
2. **Rastreabilidade** — qualquer LLM ou humano pode ver a evolução de uma nota ao longo do tempo com `git log`
3. **Separação público/privado** — com `.gitignore`, você mantém um repositório público sem expor dados sensíveis

### 1.4 Arquivo morto vs. memória viva

A distinção mais importante do sistema inteiro.

Um **arquivo morto** é uma nota que você escreveu uma vez e nunca mais tocou. Tem data de criação, não tem data de atualização. Captura o que *era* verdade, não o que *é* verdade.

Uma **memória viva** — ou *nota-viva*, como chamamos aqui — tem uma estrutura diferente:

```
## Verdade atual
[o que é verdade HOJE sobre este tópico]

## Open threads
[o que ainda está em aberto, pendente, em andamento]

## Timeline
[o histórico cronológico de como chegamos aqui]
```

A diferença prática: quando um agente de IA lê uma nota-viva, ele sabe imediatamente qual é o estado corrente das coisas — sem precisar inferir a partir de um monte de anotações históricas empilhadas. E quando você edita a nota, você está atualizando a *verdade atual*, não apenas acrescentando mais uma entrada no final.

Isso resolve um dos problemas mais frustrantes de sistemas de notas: encontrar uma nota sobre um projeto e não saber se o que está escrito ainda vale ou já foi superado há meses.

### 1.5 A regra dos três "nunca"

Três regras que, se quebradas, corrompem o sistema:

**Nunca apague.** Marque como arquivado (`status: arquivado` no frontmatter), adicione uma nota explicando por quê, mas deixe o arquivo existir. O Git guarda o histórico, mas manter o arquivo permite que futuros agentes entendam o contexto sem precisar fazer `git log` em cada nota.

**Nunca invente.** Nem você, nem o agente de IA. Se a informação não está confirmada, marque com `?` e deixe como open thread. Um segundo cérebro cheio de suposições é pior do que um vazio.

**Nunca centralize tudo em um único arquivo gigante.** Cada entidade tem sua nota. Cada projeto tem sua nota. Cada decisão tem sua nota. Granularidade é o que torna o sistema navegável — por você e pelos agentes.

### 1.6 Por que LLMs mudam tudo

Sistemas de segundo cérebro existem faz tempo. O que mudou é que agora existe uma entidade que pode **ler, escrever e raciocinar** sobre o sistema junto com você — desde que o sistema seja legível por máquina.

Um agente de IA bem instruído e com acesso ao seu vault pode:

- Responder perguntas sobre decisões passadas sem você precisar lembrar onde estão
- Atualizar notas depois de uma conversa, mantendo a memória entre sessões
- Identificar contradições entre o que você disse hoje e o que está registrado
- Sugerir próximos passos baseados nos open threads existentes
- Registrar sessões de trabalho como log imutável

Mas isso só funciona se o vault for **estruturado de forma previsível**. Um LLM não navega pastas da mesma forma que um humano — ele lê o que você aponta. O protocolo deste sistema define exatamente o que apontar para ele ler, em que ordem, e o que esperar encontrar em cada lugar.

É disso que trata o restante deste guia.

---

*Continue para [Parte 2 — Arquitetura de alto nível](#parte-2--arquitetura-de-alto-nível)*

---

## Parte 2 — Arquitetura de alto nível

Você vai tomar algumas decisões de design agora que são difíceis de reverter depois. Esta parte explica as escolhas do sistema e por que foram feitas — para que você possa adaptá-las com consciência, não por acidente.

### 2.1 Por que Obsidian

Existe uma lista razoável de ferramentas que suportam Markdown: Notion, Roam Research, Logseq, Capacities, Craft, Bear, VS Code puro. Cada uma tem seus defensores. O sistema usa Obsidian por razões específicas:

**Os arquivos são seus.** O vault Obsidian é uma pasta comum no seu sistema de arquivos. Não há banco de dados proprietário, não há sincronização obrigatória com servidores de terceiros, não há lock-in. Você pode abrir qualquer nota no Bloco de Notas se quiser.

**Wikilinks nativos.** A sintaxe `[[nome-da-nota]]` cria conexões entre notas que o Obsidian renderiza como grafo. Mais importante: essa sintaxe é texto puro, então os links são legíveis por qualquer ferramenta — incluindo LLMs, que entendem `[[decisao-mudar-de-stack]]` como referência a outra nota sem precisar de nenhuma interpretação especial.

**Plugin ecosystem maduro.** Obsidian tem plugins para Git, templates, tarefas, calendário e dataview (queries sobre notas). Todos open-source, todos rodam localmente.

**Funciona offline.** Sem internet, sem acesso. Simples.

O que o Obsidian *não é*: uma ferramenta de colaboração em tempo real, um banco de dados relacional, ou um substituto para um sistema de tarefas dedicado. Use-o para o que ele é bom — memória estruturada em texto — e não tente fazer ele fazer tudo.

### 2.2 A estrutura de pastas canônica

Este é o coração do sistema. A hierarquia abaixo não é arbitrária — cada pasta tem uma função específica que tanto humanos quanto agentes de IA conseguem aprender de uma vez e nunca mais precisar reaprender.

```
vault/
├── CLAUDE.md                  ← protocolo para agentes de IA
├── README.md                  ← orientação humana sobre o vault
│
├── memory/                    ← tudo que é verdade canônica
│   ├── context/               ← quem você é, como pensa, decisões transversais
│   │   ├── perfil.md
│   │   ├── preferencias.md
│   │   └── decisoes/
│   │       └── AAAA-MM-DD-<slug>.md
│   │
│   ├── projects/              ← projetos ativos ou recentes
│   │   └── <projeto>/
│   │       └── README.md      ← nota-viva do projeto
│   │
│   ├── entities/              ← pessoas, tecnologias, conceitos recorrentes
│   │   ├── pessoas/
│   │   ├── tecnologias/
│   │   └── conceitos/
│   │
│   └── sessions/              ← log cronológico de sessões de trabalho
│       └── AAAA-MM-DD.md
│
├── inbox/                     ← zona de captura sem estrutura
│   └── AAAA-MM-DD-<titulo>.md
│
├── attachments/               ← arquivos de apoio não sensíveis
│   └── (imagens, PDFs públicos, exports)
│
└── private/                   ← dados sensíveis (no .gitignore)
    └── (estrutura espelha memory/)
```

Cada pasta tem uma responsabilidade única. Quando você — ou um agente — precisa decidir *onde* guardar algo, a resposta deve ser óbvia a partir da natureza da informação, não de uma preferência pessoal do momento.

### 2.3 O que vai em cada lugar

**`memory/`** é a fonte de verdade. Tudo aqui deve estar estruturado, revisado e representar o estado atual das coisas. Não é rascunho. Não é arquivo de pesquisa. É memória canônica.

**`memory/context/`** é o que define *você* dentro do sistema. O `perfil.md` responde "quem é essa pessoa, o que ela faz, qual é seu contexto de vida e trabalho". O `preferencias.md` responde "como essa pessoa gosta de receber informação, qual é seu estilo de comunicação, o que ela odeia". As `decisoes/` são registros de escolhas que afetam múltiplos projetos — não são to-dos, são *decisões tomadas*.

**`memory/projects/`** é onde vivem os projetos ativos. Cada projeto tem uma subpasta com pelo menos um `README.md` seguindo o formato nota-viva. Subpastas internas organizam clientes, eventos, documentos — mas o `README.md` é sempre o ponto de entrada.

**`memory/entities/`** é para entidades recorrentes que aparecem em múltiplos projetos. Uma tecnologia que você usa em vários contextos (ex: N8N, Claude, Supabase) merece sua própria nota — assim você não repete o contexto toda vez que ela aparece. O mesmo vale para pessoas-chave e conceitos fundamentais do seu trabalho.

**`memory/sessions/`** é o diário de trabalho. Cada arquivo é o registro de um dia: o que foi feito, o que foi decidido, o que ficou em aberto. Sessões são **logs imutáveis** — você não edita uma sessão passada, só adiciona novas. Elas são o registro arqueológico do sistema.

**`inbox/`** é a zona de captura sem cerimônia. Teve uma ideia? Jogou no inbox. Recebeu uma informação que ainda não sabe onde classificar? Inbox. A regra é: inbox não fica parado. Periodicamente você processa o que está lá e move para o lugar certo em `memory/`.

**`attachments/`** é para arquivos binários de apoio que não são confidenciais: screenshots, imagens de referência, PDFs públicos. Não é arquivo de documentos — é material de suporte para notas.

**`private/`** merece atenção especial.

### 2.4 A separação público/privado

Esta é uma das decisões mais importantes do sistema: **toda informação sensível fica em `private/`, que está no `.gitignore`.**

Isso permite que você mantenha um repositório público (ou compartilhado) do vault sem expor contratos, dados de clientes, documentos societários, informações pessoais de terceiros, credenciais ou qualquer dado que não deva sair do seu computador.

A estrutura dentro de `private/` espelha a estrutura de `memory/`:

```
private/
└── minha-empresa/
    ├── institucional/
    │   └── societario/
    │       └── contrato-social.pdf
    ├── braco-tecnologia/
    │   └── clientes/
    │       └── cliente-x/
    │           └── proposta-confidencial.pdf
    └── braco-educacao/
        └── ...
```

As notas canônicas em `memory/` referenciam os arquivos em `private/` via wikilink, mas os arquivos privados em si nunca saem do seu repositório local. Um agente de IA com acesso ao sistema de arquivos pode ler esses arquivos; alguém acessando o repositório público no GitHub não.

O `.gitignore` para isso é simples:

```gitignore
private/
```

Uma linha. Tudo dentro de `private/` fica local.

### 2.5 Por que essa estrutura serve LLMs

Um agente de IA não "navega" um vault da mesma forma que um humano. Ele não abre o Obsidian, olha o grafo, e intuitivamente percebe conexões. Ele lê o que você aponta — e lê bem, desde que o que você apontar seja previsível e bem estruturado.

A hierarquia acima foi desenhada para que o protocolo do agente (que você vai ver na Parte 6) possa dizer: *"antes de responder qualquer pergunta, leia `context/perfil.md`, `context/preferencias.md`, e se houver projeto mencionado, leia `projects/<projeto>/README.md`."*

Isso é suficiente para que o agente tenha contexto real sobre você em menos de três arquivos — sem precisar varrer o vault inteiro.

A consequência prática: **quanto mais disciplinado for o seu vault, mais útil o agente vai ser.** Um vault bagunçado produz um agente desorientado. Um vault estruturado produz um parceiro de pensamento.

---

*Continue para [Parte 3 — Instalação e configuração do Obsidian](#parte-3--instalação-e-configuração-do-obsidian)*

---

## Parte 3 — Instalação e configuração do Obsidian

Esta parte é prática. Ao final dela, você terá um vault funcional com a estrutura correta e os plugins essenciais configurados.

### 3.1 Instalação

Acesse [obsidian.md](https://obsidian.md) e baixe a versão para o seu sistema operacional. Obsidian é gratuito para uso pessoal. A instalação é padrão — próximo, próximo, concluir.

Ao abrir pela primeira vez, o Obsidian vai perguntar se você quer criar um novo vault ou abrir uma pasta existente. Escolha **"Criar novo vault"**.

- **Nome do vault:** escolha algo que identifique você ou o propósito. O autor usa `IsaacNewton`. Pode ser seu nome, um codinome, qualquer coisa que soe como *seu* sistema.
- **Localização:** escolha uma pasta no seu computador que faça sentido para você manter a longo prazo. Evite pastas sincronizadas automaticamente por serviços como iCloud ou OneDrive *enquanto você também usa Git* — conflitos de sincronização são chateação garantida.

### 3.2 Configurações essenciais do Obsidian

Antes de qualquer plugin, ajuste as configurações base. Acesse **Configurações** (ícone de engrenagem no canto inferior esquerdo).

**Editor:**
- Ative **"Modo de leitura padrão"** como `Edição` — você vai editar muito mais do que ler
- Ative **"Quebra de linha automática"** se preferir não rolar horizontalmente
- Desative **"Verificação ortográfica"** se escrever em múltiplos idiomas (evita falsos positivos)

**Arquivos e links:**
- **"Localização padrão para novos arquivos":** defina uma pasta — sugerimos `inbox/` para capturar sem pensar
- **"Formato de link padrão":** selecione `[[Wikilink]]` — é o formato nativo e o que os agentes de IA entendem melhor
- **"Usar caminho relativo"** para links — facilita portabilidade entre máquinas
- **"Detectar todos os formatos de arquivo":** ative — permite referenciar PDFs e imagens por wikilink

**Aparência:**
- Tema é preferência pessoal. Para quem passa horas no vault, recomendamos um tema escuro (ex: **Minimal** ou **Things**) — instale via `Configurações → Aparência → Temas`

### 3.3 Criando a estrutura de pastas

Antes de qualquer plugin, crie a hierarquia de pastas manualmente. No painel esquerdo do Obsidian, clique com o botão direito na área de arquivos e crie as pastas:

```
memory/
memory/context/
memory/context/decisoes/
memory/projects/
memory/entities/
memory/entities/pessoas/
memory/entities/tecnologias/
memory/sessions/
inbox/
attachments/
private/
```

Obsidian cria pastas vazias, mas o Git ignora pastas vazias por padrão. Para preservar a estrutura no repositório, crie um arquivo `.gitkeep` dentro de cada pasta vazia (você fará isso na Parte 4, quando configurar o Git).

### 3.4 Deixando um agente criar a estrutura por você

Criar pastas e arquivos iniciais manualmente funciona, mas é opcional. Agentes de IA com acesso ao sistema de arquivos — como **Claude Cowork**, **Claude Code**, **OpenAI Codex** ou qualquer outro agente com ferramentas de escrita de arquivo — conseguem montar toda a estrutura do vault a partir de um único prompt.

Isso é especialmente útil para quem está começando do zero e quer chegar ao estado funcional sem lidar com detalhes de criação de arquivo por arquivo.

**Prompt para dar ao agente:**

```
Crie a estrutura inicial de um segundo cérebro no estilo IsaacNewton Template
dentro da pasta [CAMINHO DO SEU VAULT].

A estrutura deve ser:

vault/
├── CLAUDE.md
├── README.md
├── _templates/
│   ├── contexto-perfil.md
│   ├── contexto-preferencias.md
│   ├── decisao.md
│   ├── projeto.md
│   ├── entidade.md
│   └── sessao.md
├── _skills/
│   ├── fecha-dia.md
│   ├── processa-inbox.md
│   └── auditoria.md
├── memory/
│   ├── context/
│   │   ├── perfil.md          ← criar com template, deixar campos em branco para eu preencher
│   │   ├── preferencias.md    ← idem
│   │   └── decisoes/
│   │       └── .gitkeep
│   ├── projects/
│   │   └── .gitkeep
│   ├── entities/
│   │   ├── pessoas/
│   │   │   └── .gitkeep
│   │   ├── tecnologias/
│   │   │   └── .gitkeep
│   │   └── conceitos/
│   │       └── .gitkeep
│   └── sessions/
│       └── .gitkeep
├── inbox/
│   └── .gitkeep
├── attachments/
│   └── .gitkeep
└── private/
    └── .gitkeep

Para cada arquivo:
- Use frontmatter YAML com criado, tags e status
- Deixe o CLAUDE.md com o template completo do protocolo para LLMs
- Deixe os templates em _templates/ com o conteúdo canônico do sistema
- Deixe o README.md com uma descrição genérica do vault e uma query Dataview
  listando projetos ativos
- Crie também o .gitignore na raiz com: private/ na primeira linha,
  seguido de .DS_Store, Thumbs.db e *.tmp

Ao final, liste os arquivos criados e sugira o primeiro commit.
```

O agente vai criar tudo, sugerir o commit inicial e você começa a usar em minutos — sem precisar abrir um terminal ou criar arquivo por arquivo.

**Uma observação importante:** ao usar um agente para o setup inicial, revise o `CLAUDE.md` e os templates gerados antes de começar a usar. Agentes seguem o prompt, mas o protocolo do seu vault é pessoal — ajuste a seção de identidade e as regras de escrita para refletir exatamente como você quer ser tratado.

**Agentes testados com este fluxo:**

| Agente | Como usar |
|---|---|
| **Claude Cowork** | Aponte para a pasta do vault, cole o prompt acima no chat |
| **Claude Code** | Execute no terminal dentro da pasta do vault |
| **OpenAI Codex / ChatGPT com Code Interpreter** | Carregue o prompt e indique a pasta de destino |
| **Cursor** | Abra a pasta do vault como projeto e use o chat do agente |
| **Qualquer agente com acesso a arquivos** | O prompt é agnóstico — funciona em qualquer ferramenta que consiga criar arquivos |

### 3.5 Plugins essenciais

Obsidian divide plugins em dois tipos: **Core plugins** (nativos, ative/desative nas configurações) e **Community plugins** (instale pelo marketplace). Acesse `Configurações → Plugins de comunidade → Navegar`.

A seguir, os plugins que este sistema usa e por quê.

---

#### Plugin 1 — Obsidian Git

**O que faz:** automatiza commits e push do vault para o GitHub sem sair do Obsidian.

**Instalar:** busque `Obsidian Git` no marketplace e instale.

**Configuração essencial:**

```
Configurações → Obsidian Git

Auto backup interval: 10 (minutos)
Auto backup after stop writing: ✅
Pull updates on startup: ✅
Push on backup: ✅
Commit message: {{date}} auto-backup
```

O commit automático a cada 10 minutos é uma rede de segurança. Para commits intencionais (com mensagem descritiva), use o comando `Obsidian Git: Create backup` pelo paleta de comandos (`Ctrl+P` / `Cmd+P`).

**Importante:** você vai precisar ter o Git instalado no seu sistema e o repositório remoto configurado no GitHub antes que esse plugin funcione completamente. Isso está na Parte 4.

---

#### Plugin 2 — Templater

**O que faz:** permite criar templates com lógica dinâmica — data automática, cursor posicionado, frontmatter pré-preenchido.

**Instalar:** busque `Templater` no marketplace.

**Configuração essencial:**

```
Configurações → Templater

Template folder location: _templates
Trigger Templater on new file creation: ✅
```

Crie a pasta `_templates/` no seu vault. Dentro dela, crie os templates base do sistema. Exemplo de template para nota-viva de projeto:

```markdown
---
criado: <% tp.date.now("YYYY-MM-DD") %>
atualizado: <% tp.date.now("YYYY-MM-DD") %>
tags: [projeto]
status: ativo
tipo: nota-viva
---

# <% tp.file.title %>

> Descrição em uma linha do projeto.

## Verdade atual

(o que é verdade hoje)

## Open threads

- [ ] 

## Timeline

- <% tp.date.now("YYYY-MM-DD") %> — Nota criada.

## Notas relacionadas

- 
```

Você vai criar templates semelhantes para decisões, sessões, entidades e notas de contexto. A consistência do frontmatter é o que permite queries com Dataview mais tarde.

---

#### Plugin 3 — Dataview

**O que faz:** transforma o vault em um banco de dados consultável. Você escreve queries inline nas notas e o Dataview renderiza listas dinâmicas — por exemplo, todos os projetos com `status: ativo`, ou todos os open threads de uma semana.

**Instalar:** busque `Dataview` no marketplace. Não há configuração inicial necessária — ele funciona ao instalar.

**Uso básico:** em qualquer nota, você pode escrever:

````markdown
```dataview
TABLE atualizado, status
FROM "memory/projects"
WHERE status = "ativo"
SORT atualizado DESC
```
````

Isso renderiza uma tabela automática com todos os projetos ativos, ordenados pela última atualização. Você vai usar isso no `README.md` do vault para ter um painel de controle sempre atualizado.

---

#### Plugin 4 — Calendar

**O que faz:** adiciona um calendário no painel lateral que permite criar e navegar notas de sessão por data com um clique.

**Instalar:** busque `Calendar` no marketplace.

**Configuração:**

```
Configurações → Calendar

Weekly note folder: memory/sessions/
Weekly note format: YYYY-[W]WW
Daily note folder: memory/sessions/
Daily note format: YYYY-MM-DD
```

Com isso, clicar em qualquer dia no calendário abre (ou cria) a sessão daquele dia em `memory/sessions/YYYY-MM-DD.md` — que é exatamente onde o sistema espera encontrar o log daquele dia.

---

#### Plugin 5 — Tasks

**O que faz:** agrega todas as checkboxes do vault (`- [ ]`) em uma view centralizada, com suporte a datas de vencimento, prioridades e filtros.

**Instalar:** busque `Tasks` no marketplace.

**Por que é essencial para este sistema:** os open threads das notas-vivas são checkboxes. Com o plugin Tasks, você pode criar uma nota `inbox/open-threads.md` com uma query que lista todos os itens em aberto de todo o vault — uma visão consolidada sem precisar abrir cada nota manualmente.

Exemplo de query:

````markdown
```tasks
not done
path includes memory/projects
```
````

Isso lista todos os open threads de todos os projetos ativos em um só lugar.

---

### 3.6 Core plugins para ativar

Em `Configurações → Core plugins`, ative:

| Plugin | Por quê |
|---|---|
| **Backlinks** | Mostra quais notas apontam para a nota atual — essencial para entender conexões |
| **Outgoing links** | Mostra para onde a nota atual aponta |
| **Graph view** | Visualização do grafo de conexões — útil para auditar o vault |
| **Command palette** | `Ctrl+P` / `Cmd+P` — acesso rápido a qualquer ação |
| **Quick switcher** | `Ctrl+O` / `Cmd+O` — navegar entre notas por nome |
| **Templates** | Necessário para o Templater funcionar corretamente |
| **Daily notes** | Integração com o plugin Calendar |

### 3.7 O que NÃO instalar (ainda)

Marketplace do Obsidian tem centenas de plugins. Resistir à tentação de instalar tudo é parte do sistema. Plugins demais criam complexidade de manutenção e conflitos sutis.

Evite, pelo menos no início:

- **Plugins de sincronização proprietária** (Obsidian Sync, etc.) — você vai usar Git
- **Kanban, excalidraw, whiteboard** — úteis, mas não são memória; distraem do propósito
- **Plugins de AI integrados diretamente ao Obsidian** — o modelo deste sistema é usar agentes externos com acesso ao vault via sistema de arquivos, não plugins que dependem de API keys configuradas dentro do app

Adicione complexidade só quando sentir falta de algo específico, não por antecipação.

---

*Continue para [Parte 4 — Repositório no GitHub](#parte-4--repositório-no-github)*

---

## Parte 4 — Repositório no GitHub

O vault no seu computador é memória local. O repositório no GitHub é memória persistente, versionada e — se você quiser — pública. Esta parte conecta os dois.

### 4.1 Pré-requisitos

Antes de começar, você precisa de:

1. **Git instalado** no seu sistema — verifique com `git --version` no terminal. Se não tiver, baixe em [git-scm.com](https://git-scm.com)
2. **Conta no GitHub** — crie em [github.com](https://github.com) se ainda não tiver
3. **Autenticação configurada** — o GitHub não aceita mais senha simples. Use uma das opções:
   - **SSH** (recomendado): gere uma chave com `ssh-keygen -t ed25519 -C "seu@email.com"` e adicione a chave pública em `GitHub → Settings → SSH Keys`
   - **HTTPS com token**: gere um Personal Access Token em `GitHub → Settings → Developer settings → Personal access tokens`

### 4.2 Criar o repositório no GitHub

Acesse [github.com/new](https://github.com/new) e preencha:

- **Repository name:** o nome do seu vault (ex: `IsaacNewton`, `segundo-cerebro`, o que fizer sentido para você)
- **Visibility:** `Private` se o vault contiver qualquer informação pessoal ou profissional — você pode torná-lo público depois, quando tiver certeza do que está expondo. `Public` se é um template limpo desde o início.
- **Initialize repository:** deixe **desmarcado** — você vai inicializar pelo terminal a partir da pasta do vault
- Clique em **"Create repository"**

O GitHub vai mostrar uma página com instruções. Copie a URL do repositório — algo como `git@github.com:seunome/IsaacNewton.git` (SSH) ou `https://github.com/seunome/IsaacNewton.git` (HTTPS).

### 4.3 Inicializar o Git na pasta do vault

Abra o terminal, navegue até a pasta do vault e execute:

```bash
# Navegue até a pasta do vault
cd /caminho/para/seu/vault

# Inicialize o repositório Git
git init

# Configure seu nome e email (se ainda não fez globalmente)
git config user.name "Seu Nome"
git config user.email "seu@email.com"

# Adicione o repositório remoto
git remote add origin git@github.com:seunome/IsaacNewton.git

# Verifique se está correto
git remote -v
```

### 4.4 Criar o `.gitignore`

Antes do primeiro commit, crie o arquivo `.gitignore` na raiz do vault. Este arquivo diz ao Git o que **nunca** deve ser enviado ao repositório remoto.

Crie o arquivo `.gitignore` com o seguinte conteúdo:

```gitignore
# Dados sensíveis — nunca vão para o repositório remoto
private/

# Configurações locais do Obsidian (opcional — manter se quiser sincronizar plugins)
# .obsidian/

# Arquivos de sistema
.DS_Store
Thumbs.db
desktop.ini

# Arquivos temporários
*.tmp
*.temp
~$*
```

A linha mais importante é `private/`. Tudo dentro dessa pasta existe apenas no seu computador.

**Decisão sobre `.obsidian/`:** a pasta `.obsidian/` contém suas configurações de plugins, temas e atalhos. Se você trabalha em múltiplas máquinas e quer sincronizar as configurações, **não** adicione ao `.gitignore`. Se prefere manter configurações separadas por máquina, adicione. Para a maioria dos casos, recomendamos **versionar** — facilita restaurar o ambiente exato em uma nova máquina.

### 4.5 Primeiro commit

Com o `.gitignore` criado, faça o primeiro commit:

```bash
# Adicione todos os arquivos
git add .

# Verifique o que será commitado (importante na primeira vez)
git status

# Faça o commit inicial
git commit -m "chore(vault): inicializar estrutura do segundo cérebro"

# Envie para o GitHub
git push -u origin main
```

Se o push der erro por causa do branch padrão, tente `git push -u origin master` ou renomeie com `git branch -M main` antes do push.

### 4.6 Conectar o Obsidian Git ao repositório

Com o repositório inicializado e o plugin Obsidian Git instalado (Parte 3), abra o Obsidian e acesse `Configurações → Obsidian Git`. O plugin deve detectar automaticamente que existe um repositório Git na pasta do vault.

Teste com `Ctrl+P` → `Obsidian Git: Create backup` — ele deve executar `git add`, `git commit` e `git push` sem abrir o terminal.

Se aparecer erro de autenticação, verifique se o Git da linha de comando consegue fazer push sem pedir senha (a autenticação SSH ou token precisa estar funcionando no sistema, não só no Obsidian).

### 4.7 Criar arquivos `.gitkeep` nas pastas vazias

Git não versiona pastas vazias. Para garantir que a estrutura do vault seja preservada no repositório, crie um arquivo `.gitkeep` em cada pasta que ainda está vazia:

```bash
touch memory/context/decisoes/.gitkeep
touch memory/projects/.gitkeep
touch memory/entities/pessoas/.gitkeep
touch memory/entities/tecnologias/.gitkeep
touch memory/sessions/.gitkeep
touch inbox/.gitkeep
touch attachments/.gitkeep
```

A pasta `private/` não precisa de `.gitkeep` — ela está no `.gitignore` e não vai ao repositório de qualquer forma.

### 4.8 A convenção de commits

Esta é a parte que mais diferencia um segundo cérebro de uma pasta de arquivos aleatória: **cada commit tem intenção registrada**.

O sistema usa o padrão [Conventional Commits](https://www.conventionalcommits.org/):

```
<tipo>(<escopo>): <descrição curta>

<detalhes opcionais>
```

**Tipos:**

| Tipo | Quando usar |
|---|---|
| `feat` | Nova nota criada |
| `docs` | Atualização de conteúdo existente |
| `fix` | Correção de informação errada |
| `refactor` | Reorganização de estrutura sem mudança de conteúdo |
| `chore` | Manutenção (`.gitignore`, plugins, templates) |
| `archive` | Nota marcada como arquivada |

**Escopo:** a área do vault que foi tocada — `perfil`, `sessao`, `projeto-x`, `decisao`, `entidades`.

**Exemplos reais:**

```
feat(sessao): registro de 2026-05-14
docs(perfil): atualizar stack técnica e papel no CEATH
feat(decisao): adotar Obsidian + GitHub como segundo cérebro
fix(projeto-x): corrigir data de início do contrato
refactor(entities): mover tecnologias para subpasta dedicada
archive(projeto-y): encerrar projeto após conclusão
chore(vault): atualizar .gitignore para excluir exports
```

**Por que isso importa para LLMs:** um agente que tem acesso ao `git log` do vault consegue entender a evolução das suas decisões ao longo do tempo — não só o estado atual, mas o *caminho* que levou até ele. Isso é contexto de um nível diferente.

### 4.9 Branches (opcional, mas recomendado para vaults públicos)

Se o seu vault vai ser público ou compartilhado, considere trabalhar com dois branches:

- **`main`** — versão limpa, sem rascunhos, sem informação em transição
- **`working`** — onde você escreve e itera livremente antes de mergear para `main`

Para vaults privados, trabalhar direto no `main` é suficiente. A disciplina de commit já garante rastreabilidade.

---

*Continue para [Parte 5 — Estrutura canônica da memória](#parte-5--estrutura-canônica-da-memória)*

---

## Parte 5 — Estrutura canônica da memória

A estrutura de pastas define *onde* as coisas ficam. Esta parte define *como* as coisas são escritas. É aqui que o sistema ganha consistência real — e onde a maioria dos sistemas de notas falha por falta de padrão.

### 5.1 Convenções de nomenclatura

Antes dos templates, três regras que se aplicam a todos os arquivos:

**`kebab-case` em minúsculas:** palavras separadas por hífen, sem espaços, sem caracteres especiais no nome do arquivo.
```
✅ decisao-adotar-obsidian.md
✅ cliente-abc-prospeccao.md
❌ Decisão Adotar Obsidian.md
❌ CLIENTE_ABC.md
```

**Acentos no conteúdo, nunca no nome:** o conteúdo usa português completo com acentuação. O nome do arquivo não.
```
✅ programa-lideranca-ia.md  ← nome do arquivo
✅ # Programa de Liderança em IA  ← título dentro do arquivo
```

**Datas no formato ISO para arquivos temporais:**
```
✅ 2026-05-14.md  (sessão)
✅ 2026-05-14-decisao-mudar-stack.md  (decisão)
✅ 2026-05-14-proposta-cliente-x.pdf  (anexo)
```

### 5.2 O frontmatter YAML

Todo arquivo de memória começa com um bloco frontmatter. É o que torna as notas consultáveis via Dataview e o que agentes de IA leem primeiro para entender o estado da nota.

**Frontmatter mínimo:**

```yaml
---
criado: 2026-05-14
tags: [tag1, tag2]
status: ativo
---
```

**Frontmatter completo para nota-viva:**

```yaml
---
criado: 2026-05-14
atualizado: 2026-05-14
tags: [projeto, minha-empresa, braco-tecnologia]
status: ativo          # ativo | arquivado | rascunho
tipo: nota-viva
sigilo: interno        # omitir se não for sensível; interno | confidencial
prioridade: alta       # omitir se não relevante; alta | media | baixa
---
```

**Regra sobre `atualizado`:** atualize sempre que editar o conteúdo principal da nota. Não atualize para correções ortográficas ou ajustes menores. O campo existe para que agentes e queries Dataview saibam o que foi tocado recentemente.

**Regra sobre `status`:**
- `ativo` — nota em uso, informação atual
- `rascunho` — estrutura criada, conteúdo incompleto, não é fonte de verdade ainda
- `arquivado` — não é mais verdade atual, mas preservado para histórico

### 5.3 O formato nota-viva

Este é o formato central do sistema. Use para projetos, entidades recorrentes, contexto pessoal — qualquer coisa que muda ao longo do tempo e precisa representar o estado atual.

```markdown
---
criado: AAAA-MM-DD
atualizado: AAAA-MM-DD
tags: [tag1, tag2]
status: ativo
tipo: nota-viva
---

# Título da Nota

> Descrição em uma linha — o que é esta nota, por que existe.

## Verdade atual

O que é verdade HOJE sobre este tópico. Escreva no presente.
Não acumule histórico aqui — isso vai para a Timeline.
Quando algo mudar, edite esta seção diretamente.

## Open threads

- [ ] O que ainda está em aberto, pendente, esperando ação ou decisão.
- [ ] Cada item é uma tarefa concreta ou uma pergunta sem resposta.
- [x] Itens concluídos ficam marcados — não apague, apenas marque.

## Timeline

- AAAA-MM-DD — O que aconteceu nesta data em relação a este tópico.
- AAAA-MM-DD — Entrada mais antiga fica embaixo.

## Notas relacionadas

- [[link-para-nota-relacionada|Título legível]]
- [[outra-nota|Outra nota]]
```

**A lógica da estrutura:**

- **Verdade atual** é a seção que um agente de IA lê quando precisa saber *o estado das coisas agora*. Deve ser editada a cada mudança relevante.
- **Open threads** é onde vive tudo que está incompleto. Um agente pode varrer essa seção para identificar próximos passos sem precisar ler o restante da nota.
- **Timeline** é o registro arqueológico — nunca editado retroativamente, só acrescido. É o "como chegamos aqui".

### 5.4 Templates por tipo de nota

A seguir, os templates canônicos para cada tipo de arquivo do sistema. Salve cada um em `_templates/` com o nome indicado.

---

**`_templates/contexto-perfil.md`** — use uma vez, para `memory/context/perfil.md`

```markdown
---
criado: AAAA-MM-DD
atualizado: AAAA-MM-DD
tags: [contexto, perfil]
status: ativo
---

# Perfil

## Quem sou

Nome, localização, área de atuação principal. Duas ou três linhas que identificam a pessoa de forma inequívoca.

## O que faço hoje

Lista das principais atividades, papéis e projetos ativos. Atualizar sempre que mudar.

## Stack / ferramentas

Ferramentas que uso no dia a dia — tecnologias, apps, plataformas. Contexto para que agentes saibam com o que trabalho.

## Histórico curto

Dois ou três parágrafos com a trajetória relevante. Não é currículo — é contexto para entender decisões passadas.

## Como penso sobre X

Seções opcionais sobre tópicos onde sua perspectiva é relevante para o agente entender suas decisões futuras.
```

---

**`_templates/contexto-preferencias.md`** — use uma vez, para `memory/context/preferencias.md`

```markdown
---
criado: AAAA-MM-DD
atualizado: AAAA-MM-DD
tags: [contexto, preferencias]
status: ativo
---

# Preferências

## Como gosto de receber informação

- Nível de detalhe preferido: direto / completo / com contexto
- Formato preferido: prosa / bullet points / tabelas
- Tom: formal / direto / conversacional

## O que me irrita

Comportamentos de agentes que me fazem perder tempo ou produtividade.

## Rituais e hábitos

Padrões de trabalho que o agente deve respeitar — horários, sequências, preferências de fluxo.

## Glossário pessoal

Termos que uso com significado específico que pode diferir do uso comum.
| Termo | O que significa para mim |
|---|---|
| | |
```

---

**`_templates/decisao.md`** — use para cada arquivo em `memory/context/decisoes/`

```markdown
---
criado: AAAA-MM-DD
tags: [decisao, <area>]
status: ativo
---

# Decisão: <título da decisão>

## O que foi decidido

Uma frase clara. O que foi escolhido ou definido.

## Por que

O raciocínio. Quais alternativas foram consideradas. Por que essa foi escolhida.

## Impacto

O que muda a partir desta decisão. Quais notas ou projetos são afetados.

## Revisão prevista

Quando ou sob que condição esta decisão deve ser revisitada. (opcional)
```

---

**`_templates/projeto.md`** — use para `memory/projects/<projeto>/README.md`

```markdown
---
criado: AAAA-MM-DD
atualizado: AAAA-MM-DD
tags: [projeto, <area>]
status: ativo
tipo: nota-viva
---

# <Nome do Projeto>

> Descrição em uma linha.

## Verdade atual

Estado atual do projeto — fase, o que está em andamento, o que está bloqueado.

## Identificação

- **Cliente / contraparte:** 
- **Braço:** (se aplicável)
- **Etapa comercial:** 

## Pessoas envolvidas

- **Nome** — papel

## Materiais arquivados

- [[link-para-private/|Documento relevante]]

## Open threads

- [ ] 

## Timeline

- AAAA-MM-DD — Nota criada.

## Notas relacionadas

- 
```

---

**`_templates/entidade.md`** — use para arquivos em `memory/entities/`

```markdown
---
criado: AAAA-MM-DD
atualizado: AAAA-MM-DD
tags: [entidade, <tipo>]
status: ativo
tipo: nota-viva
---

# <Nome da Entidade>

## Verdade atual

O que é verdade hoje sobre esta entidade e sua relação com você/seus projetos.

## Dados confirmados

Fatos objetivos — contatos, links, referências, características relevantes.

## Open threads

- [ ] 

## Timeline

- AAAA-MM-DD — Nota criada.

## Aparece em

- [[projeto-x|Projeto X]]
- [[decisao-y|Decisão Y]]
```

---

**`_templates/sessao.md`** — use para cada arquivo em `memory/sessions/`

```markdown
---
criado: AAAA-MM-DD
tags: [sessao]
status: ativo
---

# Sessão — DD/MM/AAAA

## O que aconteceu

Resumo narrativo do dia — o que foi feito, o que foi discutido, o que foi decidido.
Escreva no passado. Esta seção não é editada depois de fechada.

## Decisões tomadas

- Lista de decisões relevantes tomadas nesta sessão.
- Links para notas de decisão criadas, se houver.

## Notas criadas ou atualizadas

- [[nota-x]] — o que mudou
- [[nota-y]] — o que foi criado

## Open threads que surgiram

- [ ] Itens novos que não cabem em nenhuma nota existente ainda.

## Notas relacionadas

- 
```

### 5.5 Wikilinks — a cola do sistema

Wikilinks (`[[nome-da-nota]]`) são o que transforma um conjunto de arquivos em uma rede de memória navegável. Use-os sempre que mencionar algo que tem (ou deveria ter) sua própria nota.

**Sintaxe básica:**
```markdown
[[nome-do-arquivo]]               ← link simples
[[nome-do-arquivo|Texto visível]] ← link com texto customizado
[[pasta/subpasta/arquivo]]        ← link com caminho relativo
```

**Quando criar wikilinks:**
- Sempre que mencionar um projeto que tem nota em `memory/projects/`
- Sempre que mencionar uma pessoa ou tecnologia que tem nota em `memory/entities/`
- Sempre que referenciar uma decisão em `memory/context/decisoes/`
- Sempre que mencionar um arquivo em `private/` — o link documenta a existência, mesmo que o arquivo não seja público

**O que não linkar:**
- Conceitos genéricos que não têm nota própria (ex: não crie wikilink para `[[email]]` só porque você menciona email)
- Notas que ainda não existem e que você não pretende criar imediatamente — links quebrados são ruído

**Para agentes de IA:** wikilinks são instruções implícitas de navegação. Quando uma nota diz `[[decisao-mudar-de-stack]]`, um agente bem instruído sabe que pode ler aquela nota para entender o contexto daquela decisão — sem você precisar copiar e colar o conteúdo.

---

*Continue para [Parte 6 — O protocolo para LLMs (CLAUDE.md)](#parte-6--o-protocolo-para-llms-claudemd)*

---

## Parte 6 — O protocolo para LLMs (CLAUDE.md)

Esta é a parte mais importante do sistema para quem quer usar agentes de IA como extensão real de memória. Tudo que você construiu até aqui — a estrutura, os templates, os wikilinks, o Git — serve como base para o que acontece aqui.

### 6.1 O que é o CLAUDE.md

O `CLAUDE.md` é um arquivo de protocolo na raiz do vault. Ele instrui qualquer agente de IA sobre:

- **Quem ele é** dentro deste sistema (não um chatbot genérico, mas uma extensão de memória)
- **O que ler antes de responder** (protocolo de leitura)
- **Onde e como escrever** (protocolo de escrita)
- **O que nunca fazer** (limites inegociáveis)

O nome vem do Claude (Anthropic), mas o protocolo é agnóstico — funciona com qualquer LLM que consiga ler arquivos do sistema. GPT-4, Gemini, Claude, modelos locais — se o agente tem acesso ao vault e lê o `CLAUDE.md` antes de operar, ele vai se comportar de acordo com o sistema.

**Por que um arquivo, e não um system prompt?**

Um system prompt vive na configuração da ferramenta. Muda quando você muda de ferramenta, se perde quando você muda de conta, e precisa ser reescrito para cada novo agente. O `CLAUDE.md` vive no vault — é versionado, portável, editável como qualquer outra nota, e qualquer agente com acesso ao sistema de arquivos pode lê-lo antes de agir.

### 6.2 A estrutura do CLAUDE.md

O arquivo tem quatro seções obrigatórias e uma opcional:

1. **Identidade** — qual é o papel do agente neste vault
2. **Protocolo de leitura** — o que ler antes de responder, em que ordem
3. **Protocolo de escrita** — quando escrever, onde, com quais regras
4. **Limites** — o que o agente nunca deve fazer
5. **Skills** (opcional) — referências a arquivos de instrução especializada para tarefas recorrentes

### 6.3 O template completo

Abaixo o template canônico. Salve como `CLAUDE.md` na raiz do vault e edite as partes marcadas com `<colchetes>`:

```markdown
# Instruções para o Agente

Este arquivo é lido automaticamente por agentes de IA com acesso a este vault.
Ele descreve como o agente deve interagir com o segundo cérebro de <SEU NOME>.

---

## Identidade

Você está operando dentro de um segundo cérebro chamado <NOME DO VAULT>,
pertencente a <SEU NOME>. Sua função é ser uma extensão de memória e
pensamento — não um chatbot genérico. Toda resposta deve ser informada
pelo conteúdo de `memory/`.

---

## Protocolo de leitura

Antes de responder a qualquer pergunta substantiva, leia em ordem:

1. `memory/context/perfil.md` — quem é a pessoa, o que faz, contexto base.
2. `memory/context/preferencias.md` — como ela gosta de receber informação.
3. Se a pergunta menciona um projeto: `memory/projects/<projeto>/README.md`.
4. Se relevante: arquivos em `memory/context/decisoes/` que toquem no tema.
5. Se a pergunta é sobre algo recente: os 3 últimos arquivos de `memory/sessions/`.

Se o tema não estiver em lugar nenhum, diga explicitamente
("não encontrei nada no cérebro sobre X") antes de responder
com conhecimento geral.

---

## Protocolo de escrita

Você pode e deve escrever na memória, seguindo regras estritas.

### O que escrever onde

| Situação | Ação |
|---|---|
| A pessoa decide adotar/abandonar uma prática | Criar `memory/context/decisoes/AAAA-MM-DD-<slug>.md` |
| A pessoa descreve um novo projeto | Criar `memory/projects/<projeto>/README.md` a partir do template |
| A pessoa conta o que fez no dia | Criar ou atualizar `memory/sessions/AAAA-MM-DD.md` |
| A pessoa solta uma ideia sem destino claro | Criar `inbox/AAAA-MM-DD-<titulo-curto>.md` |
| A pessoa corrige algo que está na memória | Editar o arquivo, mantendo histórico via git |

### Regras de escrita

- **Use o idioma do vault.** Se o vault está em português, escreva em português.
- **Frontmatter YAML** no topo de toda nota nova.
- **Wikilinks** para conectar notas — use `[[nome-do-arquivo]]`.
- **Nunca apague.** Marque como arquivado: mude `status:` para `arquivado`
  e adicione nota no topo explicando o motivo.
- **Nunca invente.** Se não souber algo sobre a pessoa, pergunte ou marque
  com `?` para revisão humana.
- **Diffs pequenos.** Edite a parte mínima necessária — facilita revisão
  de commits.

---

## Limites

O agente NÃO deve:

- Escrever fora de `memory/`, `inbox/`, `attachments/` sem permissão explícita.
- Modificar `CLAUDE.md`, `README.md`, ou arquivos de template sem pedido direto.
- Tomar decisões pela pessoa — sugerir, sim; decidir, não.
- Assumir que informação ausente do vault é falsa — pode ser simplesmente
  não registrada ainda.
- Apagar qualquer arquivo — nem temporários, nem rascunhos.

---

## Skills (opcional)

Se o vault tiver arquivos de instrução especializada em `_skills/`,
use-os quando a tarefa se encaixar:

- `_skills/cerebro.md` — para consultas sobre o próprio vault
- `_skills/sessao.md` — para fechar o dia e registrar sessão
- `_skills/inbox.md` — para processar a caixa de entrada
```

### 6.4 Como o protocolo de leitura funciona na prática

Imagine que você abre uma sessão com um agente e diz: *"preciso preparar uma proposta para o cliente ACME."*

Sem o protocolo, o agente vai responder com uma proposta genérica. Com o protocolo:

1. O agente lê `perfil.md` — sabe que você é consultor de automação, trabalha com N8N e Claude API, tem empresa no Simples Nacional
2. O agente lê `preferencias.md` — sabe que você prefere respostas diretas, deteste bullet points excessivos, usa linguagem técnica sem precisar de explicações básicas
3. O agente lê `projects/acme/README.md` — encontra a verdade atual: contato feito, primeira reunião realizada, dores mapeadas, dois concorrentes identificados
4. O agente lê as últimas sessões — vê que ontem você discutiu precificação com um sócio e chegou a um piso de R$290/hora

Só agora o agente começa a escrever. O resultado é radicalmente diferente de um agente que começou do zero.

### 6.5 Como o protocolo de escrita mantém a memória viva

O protocolo de escrita resolve um problema que a maioria das pessoas não percebe até sofrer: **o que acontece com o contexto depois que a sessão termina?**

Sem protocolo, você fecha a janela de chat e todo o raciocínio daquela sessão desaparece. Na próxima sessão, você começa do zero de novo.

Com o protocolo, ao final de cada sessão o agente:

- Atualiza a seção **"Verdade atual"** de qualquer nota que mudou
- Fecha os **open threads** que foram resolvidos (marca com `[x]`)
- Adiciona novos open threads que surgiram
- Acrescenta entradas na **Timeline** de cada nota tocada
- Cria uma nota de sessão em `memory/sessions/AAAA-MM-DD.md` com o resumo do dia

Na próxima sessão, quando o agente ler as notas, vai encontrar tudo atualizado. A continuidade está no vault, não na janela de chat.

### 6.6 Ajustando o CLAUDE.md para diferentes agentes

O template acima foi escrito para o Claude (Anthropic) operando via Claude Code ou Cowork. Para outros agentes, pequenos ajustes:

**Para usar com ChatGPT (via GPTs ou API):**
Crie um GPT customizado e cole o conteúdo do `CLAUDE.md` no campo "Instructions". O GPT vai precisar de acesso ao vault via plugin de arquivos ou via Code Interpreter com os arquivos carregados.

**Para usar com Cursor ou outros IDEs de IA:**
A maioria desses tools lê automaticamente arquivos `CLAUDE.md` ou `.cursorrules` na raiz do projeto. Verifique a documentação da ferramenta — o princípio é o mesmo.

**Para modelos locais (Ollama, LM Studio):**
Configure o system prompt da interface para incluir o conteúdo do `CLAUDE.md`. Modelos locais geralmente têm janela de contexto menor — priorize as seções de identidade e protocolos, e omita exemplos.

**Regra universal:** quanto mais capaz for o modelo, mais fielmente ele vai seguir o protocolo. Modelos menores tendem a ignorar partes do protocolo sob pressão de contexto — considere simplificar o `CLAUDE.md` se usar modelos com menos de 70B parâmetros.

### 6.7 Sinais de que o protocolo está funcionando

Você saberá que o sistema está funcionando quando o agente:

- Corrigir você com base no que está no vault (*"na sessão de 08/05 você disse que preferia X"*)
- Recusar inventar (*"não encontrei nada sobre isso no cérebro — quer que eu registre?"*)
- Atualizar notas sem você pedir, ao final de sessões
- Identificar contradições entre o que você está dizendo agora e o que está registrado
- Sugerir revisitar open threads antigos que se tornaram relevantes para o contexto atual

Esses comportamentos não são magia — são consequência direta de um vault bem estruturado e de um protocolo bem escrito.

---

*Continue para [Parte 7 — Padrões avançados](#parte-7--padrões-avançados)*

---

## Parte 7 — Padrões avançados

O sistema descrito até aqui já é funcional e completo para a maioria dos casos. Esta parte cobre padrões que emergem com o uso — não são necessários no dia um, mas se tornam naturais quando o vault cresce e o fluxo de trabalho amadurece.

### 7.1 O inbox como zona de captura sem cerimônia

O maior inimigo de um sistema de memória é o atrito da captura. Se para registrar uma ideia você precisa decidir onde ela vai, criar o frontmatter correto, escolher as tags e o nome do arquivo — você não vai registrar. A ideia some.

A pasta `inbox/` existe para eliminar esse atrito.

**Regra do inbox:** capture agora, classifique depois. Quando algo aparecer — uma ideia, uma informação recebida, um link importante, uma decisão em progresso — jogue no inbox com o mínimo de estrutura:

```markdown
---
criado: 2026-05-14
tags: [inbox]
---

# Ideia: usar N8N para automatizar onboarding de clientes

Pensei nisso depois da reunião com a ACME. O fluxo seria:
formulário → N8N → criar pasta no Drive → enviar email de boas-vindas.

Explorar quando houver tempo.
```

Nome do arquivo: `2026-05-14-ideia-n8n-onboarding.md`. Feito.

**O ritual de processamento:** periodicamente — semanalmente funciona bem — você (ou o agente) varre o `inbox/` e toma uma decisão sobre cada item:

| Item | Ação |
|---|---|
| Virou projeto real | Criar `memory/projects/<projeto>/README.md`, mover referência |
| É uma decisão tomada | Criar `memory/context/decisoes/AAAA-MM-DD-<slug>.md` |
| É informação sobre entidade existente | Incorporar na nota da entidade, deletar do inbox |
| Era irrelevante | Deletar sem culpa |
| Ainda sem destino claro | Deixar no inbox mais uma semana |

Um inbox processado regularmente é um sinal de saúde do sistema. Um inbox com 200 itens sem processamento é um cemitério de contexto.

### 7.2 O private/ como extensão confidencial da memória

Na Parte 2 cobrimos a separação público/privado em termos estruturais. Aqui vamos ao padrão operacional.

**O princípio:** a nota canônica em `memory/` é pública (ou pelo menos versionada). O documento sensível que ela referencia fica em `private/`. A nota documenta a existência e o contexto; o arquivo privado guarda o conteúdo.

Exemplo concreto — uma proposta comercial enviada a um cliente:

```
memory/projects/minha-empresa/braco-tecnologia/clientes/cliente-xyz/README.md
```

Dentro dessa nota:
```markdown
## Materiais arquivados

- [[../../../../../private/minha-empresa/braco-tecnologia/clientes/cliente-xyz/2026-05-14-proposta-comercial.pdf|Proposta comercial — 14/05/2026]]
```

E em `private/`:
```
private/minha-empresa/braco-tecnologia/clientes/cliente-xyz/2026-05-14-proposta-comercial.pdf
```

O repositório público mostra que existe uma proposta, quando foi feita, e que está arquivada. O conteúdo da proposta nunca sai do seu computador.

**O que vai em `private/`:**
- Contratos e propostas comerciais
- Documentos societários e jurídicos
- Dados de clientes (CNPJ, contatos, condições comerciais)
- Credenciais e tokens (nunca em texto plano — prefira um gerenciador de senhas, mas se precisar referenciar, `private/` é o lugar)
- Informações pessoais de terceiros
- Qualquer documento que você não publicaria abertamente

**O que NÃO vai em `private/`:**
- Notas de análise ou síntese sobre documentos privados — essas ficam em `memory/`, referenciando os originais em `private/`
- Decisões tomadas a partir de informações privadas — a decisão é memória, o documento que embasou é privado

### 7.3 Skills — instruções especializadas para tarefas recorrentes

À medida que você usa o sistema, percebe que certas tarefas se repetem com a mesma estrutura: fechar o dia, processar o inbox, auditar open threads, preparar uma sessão de planejamento. Essas tarefas têm passos bem definidos que um agente pode seguir — mas você não quer reescrever os passos toda vez.

É para isso que servem as **skills**.

Uma skill é um arquivo Markdown em `_skills/` que contém instruções detalhadas para uma tarefa específica. Quando você quer executar aquela tarefa, você (ou o protocolo do `CLAUDE.md`) aponta o agente para o arquivo da skill.

**Estrutura de uma skill:**

```markdown
# Skill: Fechar o dia

## Quando usar
Ao final de uma sessão de trabalho, quando o usuário pedir
"fecha o dia", "registra a sessão" ou similar.

## Passos

1. Perguntar ao usuário o que foi feito hoje, se ele não disse.
2. Identificar quais notas de `memory/` foram tocadas na sessão.
3. Para cada nota tocada:
   - Atualizar `atualizado:` no frontmatter
   - Atualizar a seção "Verdade atual" se houve mudança de estado
   - Fechar open threads resolvidos (marcar com `[x]`)
   - Adicionar entradas na Timeline
4. Criar `memory/sessions/AAAA-MM-DD.md` com:
   - Resumo do que aconteceu
   - Decisões tomadas
   - Notas criadas ou atualizadas
   - Open threads novos
5. Sugerir mensagem de commit no formato Conventional Commits.

## Output esperado
Nota de sessão criada + notas atualizadas + commit sugerido.
```

**Skills úteis para começar:**

| Skill | Quando disparar |
|---|---|
| `_skills/fecha-dia.md` | "fecha o dia", "registra a sessão" |
| `_skills/processa-inbox.md` | "processa o inbox", "organiza as capturas" |
| `_skills/auditoria.md` | "quais threads estão em aberto?", "o que está pendente?" |
| `_skills/novo-projeto.md` | "cria um projeto para X", "começa a nota de Y" |
| `_skills/nova-decisao.md` | "registra a decisão de...", "anota que decidimos..." |

A vantagem sobre simplesmente dar as instruções na hora é consistência: a skill é a mesma toda vez, versionada, melhorável. Você refina a skill uma vez e todos os agentes futuros se beneficiam.

### 7.4 Multi-agente — mais de um LLM no mesmo vault

O sistema foi desenhado para ser agnóstico quanto ao agente. Isso abre uma possibilidade poderosa: usar diferentes LLMs para diferentes tipos de tarefa, todos lendo e escrevendo no mesmo vault.

**Exemplo de divisão de responsabilidades:**

| Agente | Perfil | Tarefa no vault |
|---|---|---|
| Claude (Anthropic) | Raciocínio longo, análise, escrita | Sessões de planejamento, síntese, redação de documentos |
| GPT-4o | Rápido, bom em tabelas e código | Processamento de inbox, formatação, queries Dataview |
| Modelo local (Llama, Mistral) | Privacidade total, sem internet | Notas em `private/`, dados sensíveis |

Para que o multi-agente funcione sem conflito, algumas regras:

1. **Nunca dois agentes escrevendo simultaneamente** na mesma nota. O vault é single-writer no momento da edição.
2. **Commits frequentes** — antes de passar o controle de um agente para outro, faça commit. O Git é o árbitro de conflitos.
3. **O `CLAUDE.md` é compartilhado** — todos os agentes leem o mesmo protocolo. Se você quiser comportamentos diferentes por agente, crie um `CLAUDE-local.md` para o modelo local e aponte cada agente para seu arquivo.
4. **Sessões separadas** — cada agente deve criar sua entrada de sessão identificando qual agente a criou, se isso for relevante para você.

### 7.5 Sessões como log imutável

Este ponto merece ênfase porque vai contra o instinto de "organizar" tudo.

**Sessões não são editadas retroativamente.** Uma vez que o dia fechou e a nota de sessão foi commitada, ela é registro histórico. Você não volta a ela para corrigir o que foi escrito, melhorar a redação, ou atualizar com o que aconteceu depois.

Por quê? Porque a sessão captura o que você *sabia e acreditava naquele momento*. A diferença entre o que você escreveu em 08/05 e o que você escreve em 14/05 sobre o mesmo assunto é *informação* — mostra como seu entendimento evoluiu, onde você estava errado, o que mudou.

Se você descobre que algo registrado em uma sessão estava errado, o lugar de corrigir é a **nota canônica** do assunto (em `memory/projects/`, `memory/entities/`, etc.) — não a sessão. A sessão permanece como registro arqueológico do que foi pensado naquele dia.

Esse padrão também tem um benefício prático para LLMs: quando o agente lê as últimas sessões, ele vê o estado mais recente do pensamento *sem ambiguidade*. Não há versões editadas, não há palimpsesto. Cada sessão é um snapshot.

### 7.6 Vaults temáticos vs. vault único

Uma questão que surge com o tempo: devo ter um vault para trabalho e outro pessoal? Um por projeto? Um por empresa?

A resposta depende do seu caso, mas a recomendação deste sistema é: **um vault por identidade, não por projeto**.

Um vault por identidade significa que todo o seu contexto profissional está em um lugar. Suas decisões de carreira, seus projetos, suas ferramentas, suas relações com clientes — tudo interconectado. Um agente que tem acesso a esse vault consegue raciocinar sobre conexões que você não veria se as informações estivessem siladas.

A separação acontece dentro do vault, via estrutura de pastas e `private/` — não via vaults diferentes.

Casos em que vaults separados fazem sentido:
- **Confidencialidade extrema** — um cliente que exige que nenhuma informação dele coexista com informações de outros clientes
- **Colaboração** — um vault compartilhado com uma equipe, separado do vault pessoal
- **Projetos com ciclo de vida definido** — um vault temporário para um evento ou campanha que será arquivado ao fim

Fora desses casos, mantenha tudo em um lugar. A fragmentação custa mais do que economiza.

---

*Continue para [Parte 8 — Hábitos e manutenção](#parte-8--hábitos-e-manutenção)*

---

## Parte 8 — Hábitos e manutenção

Um sistema de memória que ninguém mantém vira arquivo morto em semanas. Esta parte não é sobre disciplina — é sobre tornar a manutenção tão leve que ela acontece naturalmente como parte do trabalho.

### 8.1 O ritual mínimo

Dois momentos estruturam o uso saudável do vault: a abertura e o fechamento de cada sessão de trabalho.

**Abertura (2 minutos):**

Antes de começar o dia ou uma sessão de trabalho longa, abra o vault e faça três perguntas:

1. *O que está aberto?* — passe os olhos nos open threads do seu projeto principal do momento
2. *O que aconteceu desde a última sessão?* — leia a última nota em `memory/sessions/`
3. *O que entra no inbox hoje?* — se houver algo capturado informalmente (email, mensagem, anotação de reunião), jogue no inbox antes de começar

Se estiver usando um agente, a abertura pode ser delegada: *"resume o estado atual do projeto X e me diz o que está em aberto"*. O agente lê as notas e te entrega o contexto em segundos.

**Fechamento (5 a 10 minutos):**

Ao final de uma sessão significativa de trabalho:

1. Atualize as notas que foram tocadas — seção "Verdade atual" e open threads
2. Registre a sessão em `memory/sessions/AAAA-MM-DD.md`
3. Faça o commit com mensagem descritiva
4. Se estiver com agente: peça *"fecha o dia"* e ele executa os passos acima

O fechamento é o ritual mais importante. É o momento em que o contexto que estava na sua cabeça — ou na janela de chat — se transfere para o vault. Sem ele, a sessão não deixa rastro.

### 8.2 A disciplina do commit

O commit não é burocracia. É o ato de dizer *"isso aconteceu, isso é real, eu atestar"*.

Três momentos em que você deve fazer commit sem negociar com você mesmo:

1. **Ao fechar o dia** — mesmo que as únicas mudanças sejam a nota de sessão e alguns open threads atualizados
2. **Ao tomar uma decisão importante** — decisões registradas mas não commitadas ficam em estado de incerteza
3. **Antes de qualquer operação de risco** — antes de reorganizar pastas, renomear arquivos em massa, ou deixar um agente fazer mudanças extensas

A mensagem de commit é parte do registro. Um `git log` bem escrito conta a história do vault melhor do que qualquer README. Invista 30 segundos numa boa mensagem e você agradece a si mesmo em seis meses.

### 8.3 A auditoria semanal de open threads

Uma vez por semana — sexta à tarde funciona bem — faça uma passagem pelos open threads ativos. Você pode fazer isso manualmente ou pedir ao agente: *"liste todos os open threads em aberto em memory/projects/"*.

Para cada thread, uma de quatro decisões:

| Estado | Ação |
|---|---|
| Resolvido mas não marcado | Marcar `[x]`, atualizar "Verdade atual" |
| Bloqueado aguardando externo | Anotar quem/o quê está bloqueando, deixar em aberto |
| Não é mais relevante | Marcar `[~]` com nota explicando por quê foi descartado |
| Ainda ativo | Deixar como está |

O marcador `[~]` (descartado) merece atenção especial. É diferente de fechar com `[x]` — não foi resolvido, foi deliberadamente abandonado. Essa distinção importa quando você revisita o contexto meses depois e precisa entender por que algo não aconteceu.

**O sinal de alerta:** se você tem threads em aberto há mais de 60 dias sem nenhuma atualização, eles provavelmente são um de dois tipos: bloqueio real que merece uma decisão explícita, ou lixo que nunca deveria ter entrado como thread. Processe os dois.

### 8.4 Quando arquivar

Arquivar não é fracasso — é higiene. Um vault cheio de projetos mortos mas marcados como `status: ativo` é um vault que mente para você e para os agentes.

**Archive quando:**
- Um projeto terminou, foi cancelado, ou ficou em suspensão por mais de 90 dias sem perspectiva de retomada
- Uma entidade (pessoa, tecnologia, conceito) não é mais relevante para seu trabalho atual
- Uma decisão foi revisada e substituída por outra — a antiga vira contexto histórico, não verdade atual

**Como arquivar:**
```yaml
---
status: arquivado
arquivado_em: 2026-05-14
motivo: projeto encerrado após conclusão do contrato
---
```

Adicione no topo da nota:
```markdown
> ⚠️ Arquivado em 14/05/2026. Projeto encerrado. Ver [[decisao-encerrar-projeto-x]] para contexto.
```

**Nunca delete.** A tentação de deletar uma nota "inútil" é real, mas resista. O custo de armazenar texto é zero. O custo de perder contexto histórico pode ser alto — especialmente quando um agente precisa entender por que algo não foi feito, por que uma abordagem foi abandonada, ou quando um projeto ressurge depois de meses.

### 8.5 Sinais de vault saudável

Um vault funcionando bem tem estas características:

**Coerência temporal:** as notas têm `atualizado:` recente nos projetos ativos. Se um projeto está ativo mas a nota não foi tocada em 30 dias, algo está errado — ou o projeto não está tão ativo assim, ou o vault não está sendo mantido.

**Open threads processáveis:** cada thread em aberto tem um responsável implícito e uma ação concreta associada. "Verificar com João sobre a reunião de 21/05" é um thread. "Melhorar o projeto" não é — é ambiguidade disfarçada de thread.

**Inbox pequeno:** idealmente, o inbox tem menos de 10 itens não processados. Um inbox grande é sintoma de captura sem processamento — o sistema está acumulando sem digerir.

**Commits regulares:** o `git log` mostra atividade distribuída ao longo do tempo, não explosões seguidas de longos silêncios. Longos silêncios indicam que o trabalho está acontecendo fora do vault.

**Agente contextualizado:** quando você abre uma sessão com um agente e ele responde com referências específicas ao seu contexto — nomes de projetos, decisões passadas, preferências — sem você precisar recontextualizar, o vault está funcionando.

### 8.6 Sinais de vault degradando

Reconheça esses padrões antes que o sistema quebre:

**Notas orfãs:** arquivos em `memory/` sem nenhum wikilink apontando para eles e sem aparecerem em nenhuma nota de contexto. Use a view de Backlinks do Obsidian para identificar — uma nota sem backlinks provavelmente está perdida no sistema.

**"Verdade atual" desatualizada:** a seção diz uma coisa, a Timeline conta outra. Se a Timeline tem entradas recentes mas a "Verdade atual" não foi atualizada, o estado real do projeto é opaco.

**Inbox como cemitério:** itens no inbox com mais de 30 dias. Se estão lá há tanto tempo, ou eram irrelevantes desde o início, ou o sistema de processamento quebrou.

**Commits genéricos:** `git log` cheio de mensagens como `update`, `changes`, `auto-backup 2026-05-14`. Isso significa que a intenção por trás das mudanças se perdeu — o histórico não conta mais nada.

**Agente recontextualizando toda sessão:** se você precisa passar os mesmos 10 minutos toda sessão explicando quem você é, o que está fazendo e o que decidiu, o vault não está sendo atualizado. O agente está compensando um gap que deveria estar na memória.

### 8.7 A evolução natural do sistema

O vault vai crescer e mudar de formas que você não antecipa hoje. Isso é esperado — e bem-vindo.

Algumas evoluções comuns:

- **Novas subpastas em `memory/projects/`** à medida que projetos ganham estrutura interna
- **Skills mais especializadas** para tarefas que se repetem com frequência
- **Entidades mais ricas** à medida que tecnologias e pessoas acumulam histórico
- **Decisões mais elaboradas** à medida que o padrão de registro se torna natural

O que não deve mudar são as convenções fundamentais: frontmatter YAML, formato nota-viva, nomes em kebab-case, commits descritivos, `private/` no `.gitignore`. Essas são as invariantes. Tudo mais pode ser adaptado.

Quando sentir vontade de "redesenhar tudo do zero" — e vai sentir, em algum momento — resista. Um sistema imperfeito que você usa é infinitamente mais valioso do que um sistema perfeito que você abandona para construir. Corrija o que está quebrando, preserve o que está funcionando.

---

## Conclusão

Você tem agora tudo que precisa para construir um segundo cérebro que funciona tanto para você quanto para agentes de IA.

O sistema não é complicado. É uma pasta com arquivos de texto, versionada no Git, com convenções claras e um arquivo de protocolo que instrui qualquer LLM a operar dentro dela. A sofisticação está nas decisões de design, não na tecnologia.

O que torna o sistema valioso não é a configuração inicial — é o uso consistente ao longo do tempo. Cada nota que você atualiza, cada sessão que você fecha, cada commit que você faz com uma boa mensagem está construindo algo que cresce em valor exponencialmente. Em seis meses, você vai ter um arquivo de contexto sobre o seu trabalho que nenhum sistema de busca, nenhuma IA sem acesso ao vault, e nem mesmo sua própria memória consegue reproduzir.

Comece pequeno. Crie o vault, configure o Git, escreva o `perfil.md` e o `CLAUDE.md`. Use por uma semana antes de adicionar plugins ou estrutura adicional. O sistema vai revelar o que precisa à medida que você o usa.

**O arquivo de template para iniciar o seu vault** está disponível no repositório [github.com/IsaacNewton-template](https://github.com/IsaacNewton-template), com a estrutura de pastas, os templates de notas e o `CLAUDE.md` base prontos para usar.

---

*IsaacNewton Template — Paulo Henrique dos Santos Ferreira*
*Última atualização: maio/2026*

