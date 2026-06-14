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

### twist.nix

| PR | 内容 | 状態 |
|---|---|---|
| #210 `fix/nixfmt-rename` | nixfmt 引数名変更への追従 | ✅ upstream にマージ済み |
| #212 normalize-crlf-or-cr-to-lf | 改行コード正規化 | ✅ upstream にマージ済み |
| #216 `fix/home-manager-docs` | lib.mdDoc 非推奨警告除去・doc typo 修正 | ✅ 2026-06-11 マージ済み |
| #217 `fix/ci-unit-test-glob` | CI 単体テストグロブ修正 | ✅ 2026-06-11 マージ済み（**形変更**: globstar → `find` 実装に差し替え） |
| #201 DRAFT | archive registry タイプ廃止 | DRAFT — `fix/lock-optional-version` の archiveLockData hunk と干渉する可能性あり（packageMetadata hunk は独立して有効） |
| #192 | darwin Emacs.app 対応 | オープン |
| #16 DRAFT | docs(manual) 初稿 | DRAFT — 自フォーク `docs/manual` ブランチと重複。PR 前に調整が必要（→ [[Documentation State and Plan]]） |

### org-babel

| PR | 内容 | 状態 |
|---|---|---|
| #9 `fix/params-empty-quoted-value` | 空クォートヘッダ引数値のパース修正 | ✅ 2026-06-11 マージ済み |

## 本家に追従する

**推奨: `upstream-sync` スクリプトで自動化**（`~/.local/bin/upstream-sync`）

```sh
upstream-sync          # 全 repo（twist.nix / org-babel / elisp-helpers / overrides）
upstream-sync ~/ghq/github.com/emacs-twist/twist.nix   # 1 repo のみ
```

コンフリクトなし（happy path）は完全自動。コンフリクト発生時は abort して残り repo を
継続し、終了後にコンフリクトが起きた repo 名を列挙する。

**手動で行う場合:**

```sh
git fetch upstream
git switch master
git merge --ff-only upstream/master   # 本家に完全一致（ff のみ）
git push origin master                # フォーク側も同期
git switch local
git rebase master                     # local を追いつかせる
git push --force-with-lease origin local
```

### PR がマージされた後の追従

1. **topic ブランチを削除する** — upstream にマージ済みの topic ブランチは不要になる。
   - ローカル: `git branch -d fix/xxx`
   - origin: `git push origin --delete fix/xxx`（任意。ブランチ名が残ってもよければ省略可）

2. **rebase 時のコンフリクトパターン** — 以下の状況でコンフリクトが発生しうる。

   - **PR が形を変えてマージされた場合**（例: #217 は globstar → `find` に変更された）:
     rebase 中に topic コミットが upstream の実装と衝突する。
     upstream 側の実装が既に採用されているため、`git rebase --skip` でそのコミットを捨てる。

   - **複数の topic コミットが同じファイルの末尾にテストを追加している場合**:
     各コミットを順番に replay する rebase では「add-add コンフリクト」が繰り返し発生する。
     HEAD 側（前のコミットで追加済みのテスト）と incoming（新しいテスト）を
     **両方残して**解決し、`git add` → `git rebase --continue` を繰り返す。
     また、各コンフリクト解決後に孤立した `<<<<<<< HEAD` マーカーが残る場合があるため
     `grep -n '<<<<<<' ファイル` で確認してから continue すること。

3. **emacs-config の flake.lock 更新** — local を rebase・push した後、
   emacs-config で `nix flake update twist`（または `org-babel` 等）を実行して
   新しい rev をピンし直す（→ [[Consuming from emacs-config]]）。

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
