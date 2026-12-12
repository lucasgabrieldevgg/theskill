<p align="center"><img src="assets/logo.svg" width="72" alt="theskill logo"></p>

# theskill

> A coleção de skills para polir software — processo, código, prosa, testes, commits e reviews.

[English](README.md) · **Português (BR)**

>
> Um compilado de skills de polimento de software: processo, código, prosa, testes, commits e PR reviews — agora com a Big Skill **craftsmanship** v2.0.0 de Anti Vibe Coding (processo + código + prosa, com a metodologia do `obra/superpowers` fundida). O design visual virou skill completa no repo irmão [`design`](https://github.com/lucasgabrieldevgg/design).

---

## O que é

`theskill` é uma meta-skill: um roteador que dispara em qualquer intenção de polimento e encaminha para a sub-skill certa. Mantém o inventário de skills enxuto (uma entrada só) sem sacrificar cobertura.

## As sete sub-skills

| Sub-skill | Origem | Para que serve |
| --- | --- | --- |
| **craftsmanship** | Big Skill original deste repo (síntese) — **v2.0.0** | **Anti Vibe Coding em três tracks**: PROCESSO (loop brainstorm→plano→TDD→debug sistemático→review→verificação, fundido do `obra/superpowers` MIT — gates duros, iron laws), CÓDIGO (taxonomia de slop S1–S14, naming de domínio, comentários honestos) e PROSA/GIT (sem cadência de chatbot). O track de DESIGN (16 tropos, 4 arquétipos, craft de tipografia/motion) migrou pro repo irmão [`design`](https://github.com/lucasgabrieldevgg/design) pra ambas ficarem completas. Inclui export pro Cursor (`exports/craftsmanship.mdc`). Fontes: obra/superpowers, vibe-slop-detector, vibe-superkit, garden-skills, Pangram Labs + lineage de design no repo `design` (ver `skills/craftsmanship/ATTRIBUTION.md`). |
| **impeccable** | [`pbakaus/impeccable`](https://github.com/pbakaus/impeccable) v4.5.2 (Apache 2.0) — por Paul Bakaus | Polimento de interfaces front-end: sites, dashboards, componentes, design systems, tipografia, spacing, motion, acessibilidade. Inclui 45 arquivos de referência e scripts de browser automation. |
| **stop-slop** | [`hardikpandya/stop-slop`](https://github.com/hardikpandya/stop-slop) — por Hardik Pandya | Remover padrões de escrita típicos de IA: filler phrases, structures formulaicas, voice distante, em-dashes, hedges. |
| **code-impeccable** | Original neste repo | Polimento de código sem mudar comportamento: nomes, dead code, estrutura, padrões idiomáticos, legibilidade. |
| **code-review** | [`awesome-skills/code-review-skill`](https://github.com/awesome-skills/code-review-skill) (MIT) — por awesome-skills | Review de PRs: arquitetura, performance, segurança, qualidade, bugs comuns. Referências específicas para React/Vue/Angular/Svelte/Rust/TS/Go/Python/Java/C#/Swift/Kotlin/Dart/Zig e mais. |
| **test-craft** | Original neste repo | Polimento de testes — unit, integration, e2e, property-based: nomes, assertions precisas, edge cases, fixtures, isolamento, anti-flakiness, pirâmide de testes. |
| **commit-craft** | Original neste repo | Comunicação no git: conventional commits, PR descriptions, release notes, changelogs. |

## Como usar

1. Instale a skill no seu ambiente ClawHub.
2. Peça coisas como "plan and build this feature right", "this README sounds like AI, fix it", "tighten up this function", "review my PR", "are these tests any good", "write a commit message for these changes", ou "this code looks AI-generated, make it human" / "de-slop my code" (essas vão pro craftsmanship). Pedidos visuais ("fix the design", "make it look professional", "de-slop my app") roteiam pra skill irmã `design`.
3. A skill raiz encaminha automaticamente para a sub-skill certa.

> **⚠️ Aviso — download e execução de binário (impeccable):** na primeira execução, o launcher da sub-skill `impeccable` baixa um binário upstream de <https://github.com/pbakaus/impeccable/releases> e o executa. O download só é executado após verificação SHA-256 contra o arquivo `.sha256` oficial — se a verificação falhar ou não puder ser feita, o launcher recusa o binário (fail-closed) e não executa nada. Ao instalar esta skill, você aceita esse download-e-execução.
>
> **Disciplina de tokens:** cada `SKILL.md` é a única superfície always-load. Os references são carregados sob demanda pela tabela de roteamento — carregar tudo junto derrota o roteador e queima contexto com regras que a tarefa nem usa. Isso vale pro craftsmanship (4 references) e pro code-review (30+ arquivos por linguagem): leia o roteamento, carregue só o que a tarefa pede.

## Estrutura

```
theskill/
├── SKILL.md                       # raiz roteadora
├── README.md                      # versão em inglês
├── README.pt-BR.md                # este arquivo
├── .gitignore
├── skills/
│   ├── craftsmanship/             # BIG SKILL: anti-vibe coding v2.0.0 (processo+código+prosa)
│   │   ├── SKILL.md               # roteador + contrato de craft + hard bans
│   │   ├── references/            # anti-vibe-code, the-process (do superpowers),
│   │   │                          #   prose-git, quality-gates
│   │   ├── exports/craftsmanship.mdc  # export p/ Cursor rules
│   │   └── ATTRIBUTION.md         # fontes upstream e licenças
│   │                              # (o track de design migrou p/ repo irmão `design`)
│   ├── impeccable/                # upstream: pbakaus/impeccable v4.5.2 (Apache 2.0)
│   │   ├── SKILL.md
│   │   ├── LICENSE.upstream
│   │   ├── reference/             # 45 arquivos: adapt, audit, bolder, etc.
│   │   └── scripts/               # impeccable CLI, font-index, live-browser
│   ├── stop-slop/                 # upstream: hardikpandya/stop-slop
│   │   ├── SKILL.md
│   │   ├── LICENSE.upstream
│   │   ├── CHANGELOG.upstream.md
│   │   └── references/            # examples.md, phrases.md, structures.md
│   ├── code-review/               # upstream: awesome-skills/code-review-skill (MIT)
│   │   ├── SKILL.md
│   │   ├── LICENSE.upstream
│   │   ├── reference/             # 30+ arquivos por linguagem: react, vue, rust, etc.
│   │   ├── assets/                # pr-review-template.md, review-checklist.md
│   │   └── scripts/               # pr-analyzer.py
│   ├── code-impeccable/SKILL.md   # original
│   ├── test-craft/SKILL.md        # original
│   └── commit-craft/SKILL.md      # original
├── evals/evals.json               # 13 casos de teste
└── scripts/                       # helpers compartilhados (futuro)
```

## Atribuição e licenciamento

- **craftsmanship**: síntese original (MIT) deste repo; material upstream mantém suas licenças — ver [`skills/craftsmanship/ATTRIBUTION.md`](skills/craftsmanship/ATTRIBUTION.md).
- **impeccable**: Apache 2.0, ver [`skills/impeccable/LICENSE.upstream`](skills/impeccable/LICENSE.upstream). Crédito a Paul Bakaus. Repo: <https://github.com/pbakaus/impeccable>.
- **stop-slop**: licença original, ver [`skills/stop-slop/LICENSE.upstream`](skills/stop-slop/LICENSE.upstream). Crédito a Hardik Pandya. Repo: <https://github.com/hardikpandya/stop-slop>.
- **code-review**: MIT, ver [`skills/code-review/LICENSE.upstream`](skills/code-review/LICENSE.upstream). Crédito a awesome-skills. Repo: <https://github.com/awesome-skills/code-review-skill>.
- **code-impeccable**, **test-craft**, **commit-craft**: originais deste repo, sob MIT.

---

---

## Licença

MIT para o conteúdo original — veja [`LICENSE`](LICENSE). As sub-skills `impeccable`, `stop-slop` e `code-review` mantêm suas licenças upstream (arquivo `LICENSE.upstream` de cada uma); `craftsmanship` funde material upstream que mantém as próprias licenças — veja seu `ATTRIBUTION.md`.

## Contribuindo

PRs são bem-vindos. Cada sub-skill é autocontida em `skills/<nome>/`. Para adicionar uma nova: crie a pasta, adicione um `SKILL.md` e atualize a tabela de roteamento no `SKILL.md` raiz. Para atualizar as sub-skills importadas a partir do upstream, veja a seção Contributing do [README em inglês](README.md#contributing).
