# Fork and Branch Model

このフォークは upstream に追従しつつ自分の修正を持つ運用（master=本家ミラー / local=統合 / topic=PR 単位）。

```
master ── upstream/master の純粋ミラー（直接コミットしない、ff で追従のみ）
  │
  ├ local ────── 全修正を統合した自分用ブランチ（emacs-config はこれを参照）
  │
  └ topic branches ── master から1件ずつ切る（PR 可能な状態で保持）
       fix/lock-version-error-message
       fix/write-lock-git-check
       fix/comp-native-pre-emacs30
       … （2026-06 サイクルで計 13 本 → [[Bugfix Cycle 2026-06]]）
```

- **local = master + 各 topic の合算**。topic は local に merge する。
- 本家に PR がマージされて master が進んだら local を master に rebase すれば、
  取り込み済み分は自然に消える。

## なぜこの運用か

- ソースビルド＋パッケージ単位 version lock は `emacs-overlay` では代替できないため、twist を使い続ける。
- 作り直しは割に合わない。MELPA/ELPA 形式・archive-contents・emacsmirror gitmodules・
  native-comp・IFD 回避（用語は [[Build Notes and Gotchas]] 参照）といった、過去に
  問題を踏んで得られた知見が大量にコードへ埋まっている。
- hard-fork は保守コストが高い（判断）。日々変化する外部要因への追従 — Emacs snapshot との
  一過性の非互換（例: 2026-06-10 に magit-4.3.0 が Emacs 31 でビルド失敗 → 4.5.0 で解消、
  → [[Build Notes and Gotchas]]）や ELPA archive-contents の日次ハッシュドリフト — を
  単独で抱えることになる。上流が活発なうちは上流に吸収させる方が安い。
- → 本家を追従しつつ自分の修正だけを持つ、master=本家ミラー / local=統合 / topic=PR 単位の運用に落ち着いた。

## リモート

- `origin` = `fenril058/twist.nix`（このフォーク。push 先）
- `upstream` = `emacs-twist/twist.nix`（本家。追従の入口）

`upstream` と `master` は対立しない。**`upstream` から取ってきて `master` に反映**する関係。
`master` の追跡先は `origin` のままでよい（push 既定先を upstream にすると誤 push 事故の元）。

## 統合ブランチ名は `local`（旧 `develop` から 2026-06-11 にリネーム）

`emacs-twist/twist.nix` の upstream には古い **`develop` ブランチが存在する**
（旧 lock-API 作業分：`postCommandOnGeneratingLockDir` 等。upstream/master の
9 commits 先・133 commits 後ろ）。fork 側も `develop` だった頃は GitHub の
Compare バナーが upstream/develop という無関係なブランチと比較されてしまっていた。

このため 2026-06-11 に、**3 リポジトリ（twist.nix / elisp-helpers / org-babel）
すべてで統合ブランチを `develop` → `local` にリネーム**した（リポジトリごとに
名前が違うと混乱するため、衝突のない 2 つも揃えた）。各 CLAUDE.md・
emacs-config の flake input（`github:fenril058/twist.nix/local`）も更新済み。
origin の旧 `develop` は削除済み。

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
git switch local
git rebase master                     # local を追いつかせる
git push --force-with-lease origin local
```

## twist に修正を入れる時の順序

1. `master` から topic ブランチを切る（`git switch -c fix/xxx master`）
2. 1件だけ変更し、`nix-instantiate` 等で単体確認
3. topic を local に merge → `git push origin local`
4. emacs-config で `nix flake update twist`（local の現 rev を再ピン）
5. ビルド確認
6. emacs-config を commit / push（→ [[Consuming from emacs-config]]）

## 方針

- 明確なバグは **本家へ PR して local 差分を最小化**（option A）。rebase が楽になる。
- 本家方針が固まるまでは fork local を使う（option B）。固まったら A へ移行。
