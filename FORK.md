# Fork da Liber Capital

Este repositório (`libercapital/loopy`) nasceu como fork do
[`hgflima/loopy`](https://github.com/hgflima/loopy), o upstream, e segue como
projeto independente: tem os próprios releases, a própria numeração de versão e
não sincroniza com o upstream. O que interessa a um lado passa para o outro por
cherry-pick, commit a commit.

| | Upstream | Este fork |
|---|---|---|
| Repositório | `hgflima/loopy` | `libercapital/loopy` |
| Pacote npm | `@hgflima/loopy` | `@libercapital/loopy` (Variable `NPM_PACKAGE_NAME`) |
| Releases | github.com/hgflima/loopy/releases | github.com/libercapital/loopy/releases |

O comando instalado continua sendo `loopy` e o `.deb` continua se chamando
`loopy`: não instale a versão do upstream e a do fork na mesma máquina.

## Versões

As versões dos dois projetos são independentes a partir da `v0.7.0`, a última
tag em comum. Uma mesma versão (ex.: `0.7.1`) pode ter conteúdo diferente em
cada lado. Nunca traga tags do upstream para cá: o semantic-release calcula a
versão pelas tags **deste** repositório.

```bash
git remote add upstream https://github.com/hgflima/loopy.git   # uma vez
git fetch upstream --no-tags
```

## Trazer uma mudança do upstream

```bash
git fetch upstream --no-tags
git switch -c fix/<assunto> origin/main
git cherry-pick -x <sha-do-upstream>
```

- O `-x` registra no commit de onde ele veio.
- Não traga os commits `chore(release): X.Y.Z` do upstream: versão e
  `CHANGELOG.md` daqui são gerados pelo release deste fork.
- O tipo do commit decide o release daqui: um `fix:`/`feat:` trazido do
  upstream gera uma versão nova deste fork no merge.

## Levar uma mudança para o upstream

```bash
git fetch upstream --no-tags
git switch -c fix/<assunto> upstream/main
git cherry-pick -x <sha-deste-fork>
```

Antes de abrir o PR no `hgflima/loopy`, confira que o commit não carrega nada
da identidade da Liber (lista abaixo). Correções que servem a qualquer usuário
do loopy valem a pena levar: cada uma que entra no upstream é uma divergência a
menos para cuidar no próximo cherry-pick.

## O que é só deste fork

- `package.json`: `repository`, `bugs` e `homepage` apontam para este fork
  (`node scripts/release/set-repo.mjs libercapital/loopy`). O `name` continua
  `@hgflima/loopy`; o nome publicado vem da Variable `NPM_PACKAGE_NAME`.
- Harness `.claude/` (skill `loopy` e comandos `devy:loop:*`) e `README.md`:
  rodam/instalam `@libercapital/loopy`.
- GUI: links do Sobre (`apps/menubar/src/about/About.tsx`) e a allowlist de
  URLs em `apps/menubar/src-tauri/capabilities/default.json`.
- Este `FORK.md`.
