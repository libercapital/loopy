# Fork da Liber Capital

Este repositório (`libercapital/loopy`) é o fork da Liber Capital do
[`hgflima/loopy`](https://github.com/hgflima/loopy), o upstream. A Liber
publica os próprios releases daqui para receber correções sem esperar o ciclo
do upstream.

| | Upstream | Este fork |
|---|---|---|
| Repositório | `hgflima/loopy` | `libercapital/loopy` |
| Pacote npm | `@hgflima/loopy` | `@libercapital/loopy` (Variable `NPM_PACKAGE_NAME`) |
| Releases | github.com/hgflima/loopy/releases | github.com/libercapital/loopy/releases |

O comando instalado continua sendo `loopy` e o `.deb` continua se chamando
`loopy`: não instale a versão do upstream e a do fork na mesma máquina.

## O que diverge do upstream

Mantenha esta lista curta e atualizada — é ela que diz o que pode conflitar na
próxima sincronização.

- `package.json`: `repository`, `bugs` e `homepage` apontam para este fork
  (`node scripts/release/set-repo.mjs libercapital/loopy`). O `name` continua
  `@hgflima/loopy`; o nome publicado vem da Variable `NPM_PACKAGE_NAME`.
- Harness `.claude/` (skill `loopy` e comandos `devy:loop:*`) e `README.md`:
  rodam/instalam `@libercapital/loopy`.
- GUI: links do Sobre (`apps/menubar/src/about/About.tsx`) e a allowlist de
  URLs em `apps/menubar/src-tauri/capabilities/default.json`.

## Sincronizar com o upstream

```bash
git remote add upstream https://github.com/hgflima/loopy.git   # uma vez
git fetch upstream --no-tags
git switch -c chore/sync-upstream origin/main
git merge upstream/main
```

- Busque sem as tags do upstream (`--no-tags`) e nunca as envie para cá: o
  semantic-release calcula a versão pelas tags **deste** repositório, e uma tag
  do upstream bagunçaria a sequência.
- Nos conflitos, preserve os itens da lista acima. Em `package.json`,
  `package-lock.json`, `apps/menubar/package.json` e `CHANGELOG.md`, fique com
  a versão **deste** fork — o upstream versiona por conta própria.
- Faça o merge do PR com **"Create a merge commit"**, nunca squash: o squash
  apaga o vínculo com o histórico do upstream e o próximo merge volta a
  conflitar em tudo.
- O release sai pelos commits que vieram do upstream: se a sincronização trouxe
  algum `fix:`/`feat:`, o semantic-release publica uma versão nova deste fork.

Correção que serve a qualquer usuário do loopy vai **primeiro** para o upstream
e chega aqui pela sincronização — quanto menos divergência, mais barato cada
merge.
