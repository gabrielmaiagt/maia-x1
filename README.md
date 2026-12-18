# Marketplace X1 — Maia

Marketplace de plugins do Claude com a metodologia de funis **X1 no WhatsApp**. Contém o plugin **x1-funnels**.

## Como instalar (para os alunos)

1. No Claude, abra o menu **Customize** → aba **Plugins**.
2. Clique em **Add** → **Add marketplace** → **Add from a repository** (ou "Sync from GitHub").
3. Informe este repositório no formato `OWNER/REPO` — `gabrielmaiagt/maia-x1` — ou a URL do repositório.
4. O plugin **x1-funnels** aparece na lista — clique em **Add** para instalar.

Pronto: a skill `x1-funnels` passa a ser acionada ao criar, clonar ou ajustar funis X1. Quando você atualizar este repositório, os alunos recebem a nova versão.

## Como publicar (para o dono)

Suba esta pasta para um repositório no GitHub:

```bash
cd x1-plugin
git init
git add .
git commit -m "Marketplace X1 — plugin x1-funnels"
git branch -M main
git remote add origin https://github.com/OWNER/REPO.git
git push -u origin main
```

Depois é só passar o `OWNER/REPO` para os alunos adicionarem (passo acima). Para atualizar, edite os arquivos, faça `git commit` e `git push` — os alunos recebem a atualização.

## Estrutura

```
.
├── .claude-plugin/
│   └── marketplace.json        # lista os plugins deste marketplace
└── x1-funnels/                 # o plugin
    ├── .claude-plugin/
    │   └── plugin.json
    ├── skills/
    │   └── x1-funnels/
    │       ├── SKILL.md
    │       └── references/      # os 6 docs da metodologia
    └── README.md
```
