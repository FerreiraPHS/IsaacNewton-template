---
criado: AAAA-MM-DD
tags: [vault, segundo-cerebro]
status: ativo
---

# <NOME DO VAULT>

> Segundo cérebro de <SEU NOME> — memória externalizada em texto plano,
> versionada em Git, operada com e sem agentes de IA.

---

## Projetos ativos

```dataview
TABLE atualizado, status
FROM "memory/projects"
WHERE status = "ativo"
SORT atualizado DESC
```

---

## Open threads recentes

```dataview
TASK
FROM "memory/projects"
WHERE !completed
LIMIT 20
```

---

## Estrutura

```
memory/
├── context/     ← quem você é, preferências, decisões
├── projects/    ← projetos ativos
├── entities/    ← pessoas, tecnologias, conceitos
└── sessions/    ← log diário de sessões

inbox/           ← captura sem estrutura
attachments/     ← arquivos de apoio não sensíveis
private/         ← dados sensíveis (.gitignore)
_templates/      ← templates canônicos
_skills/         ← instruções para agentes de IA
```

---

## Como usar

1. Leia o `CLAUDE.md` antes de começar — ele define o protocolo.
2. Preencha `memory/context/perfil.md` e `memory/context/preferencias.md`.
3. Para cada projeto, crie `memory/projects/<projeto>/README.md`.
4. Ao final de cada sessão, registre em `memory/sessions/AAAA-MM-DD.md`.
5. Faça commit com mensagem descritiva.

Guia completo: [IsaacNewton Template](https://github.com/FerreiraPHS/IsaacNewton-template)
