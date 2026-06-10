# Fork and Branch Model

このフォークは upstream に追従しつつ自分の修正を持つ「fork-hedge」運用。

```
master ── upstream/master の純粋ミラー（直接コミットしない、ff で追従のみ）
  │
  ├ develop ────── 全修正を統合した自分用ブランチ（emacs-config はこれを参照）
  │
  └ topic branches ── master から1件ずつ切る（PR 可能な状態で保持）
       fix/emacsclient-default
       fix/home-manager-docs
       fix/template
       fix/ci-unit-test-glob
```

- **develop = master + 各 topic の合算**。topic は develop に merge する。
- 本家に PR がマージされて master が進んだら develop を master に rebase すれば、
  取り込み済み分は自然に消える。

## リモート

- `origin` = `fenril058/twist.nix`（このフォーク。push 先）
- `upstream` = `emacs-twist/twist.nix`（本家。追従の入口）

`upstream` と `master` は対立しない。**`upstream` から取ってきて `master` に反映**する関係。
`master` の追跡先は `origin` のままでよい（push 既定先を upstream にすると誤 push 事故の元）。

## 本家に追従する

```sh
git fetch upstream
git switch master
git merge --ff-only upstream/master   # 本家に完全一致（ff のみ）
git push origin master                # フォーク側も同期
git switch develop
git rebase master                     # develop を追いつかせる
git push --force-with-lease origin develop
```

## twist に修正を入れる時の順序

1. twist.nix の `develop` にコミット → `git push origin develop`
2. emacs-config で `nix flake update twist`（develop の現 rev を再ピン）
3. ビルド確認
4. emacs-config を commit / push（→ [[Consuming from emacs-config]]）

## 方針

- 明確なバグは **本家へ PR して develop 差分を最小化**（option A）。rebase が楽になる。
- 本家方針が固まるまでは fork develop を使う（option B）。固まったら A へ移行。
