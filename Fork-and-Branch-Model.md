# Fork and Branch Model

このフォークは upstream に追従しつつ自分の修正を持つ運用（master=本家ミラー / develop=統合 / topic=PR 単位）。

```
master ── upstream/master の純粋ミラー（直接コミットしない、ff で追従のみ）
  │
  ├ develop ────── 全修正を統合した自分用ブランチ（emacs-config はこれを参照）
  │
  └ topic branches ── master から1件ずつ切る（PR 可能な状態で保持）
       fix/lock-version-error-message
       fix/write-lock-git-check
       fix/comp-native-pre-emacs30
       … （2026-06 サイクルで計 13 本 → [[Bugfix Cycle 2026-06]]）
```

- **develop = master + 各 topic の合算**。topic は develop に merge する。
- 本家に PR がマージされて master が進んだら develop を master に rebase すれば、
  取り込み済み分は自然に消える。

## リモート

- `origin` = `fenril058/twist.nix`（このフォーク。push 先）
- `upstream` = `emacs-twist/twist.nix`（本家。追従の入口）

`upstream` と `master` は対立しない。**`upstream` から取ってきて `master` に反映**する関係。
`master` の追跡先は `origin` のままでよい（push 既定先を upstream にすると誤 push 事故の元）。

## ⚠️ upstream/develop が存在する問題（2026-06-11 時点）

`emacs-twist/twist.nix` の upstream には **`develop` ブランチが存在する**（旧 lock-API 作業分：
`postCommandOnGeneratingLockDir` 等）。upstream/develop は upstream/master の **9 commits 先、
133 commits 後ろ** という非常に古い状態。

このため GitHub の Compare バナーが「develop は upstream/develop から X commits 進んでいる」と
表示され、**意味のない比較先**になる。fork の develop と upstream の develop は無関係。

**対応方針（決定待ち）**: `develop` → `my/develop` または `personal/develop` にリネームを推奨。
elisp-helpers と org-babel の upstream には develop ブランチが存在しないため、衝突するのは
twist.nix のみ。

## PR 実績（2026-06 時点）

| PR | 内容 | 状態 |
|---|---|---|
| #210 `fix/nixfmt-rename` | nixfmt 引数名変更への追従 | ✅ upstream にマージ済み |
| #212 normalize-crlf-or-cr-to-lf | 改行コード正規化 | ✅ upstream にマージ済み |
| #201 DRAFT | archive registry タイプ廃止 | DRAFT — `fix/lock-optional-version` の archiveLockData hunk と干渉する可能性あり（packageMetadata hunk は独立して有効） |
| #192 | darwin Emacs.app 対応 | オープン |
| #16 DRAFT | docs(manual) 初稿 | DRAFT — 自フォーク `docs/manual` ブランチと重複。PR 前に調整が必要（→ [[Documentation State and Plan]]） |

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

1. `master` から topic ブランチを切る（`git switch -c fix/xxx master`）
2. 1件だけ変更し、`nix-instantiate` 等で単体確認
3. topic を develop に merge → `git push origin develop`
4. emacs-config で `nix flake update twist`（develop の現 rev を再ピン）
5. ビルド確認
6. emacs-config を commit / push（→ [[Consuming from emacs-config]]）

## 方針

- 明確なバグは **本家へ PR して develop 差分を最小化**（option A）。rebase が楽になる。
- 本家方針が固まるまでは fork develop を使う（option B）。固まったら A へ移行。
