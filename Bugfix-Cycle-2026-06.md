# Bugfix Cycle 2026-06

2026-06-10〜11 に実施した体系的バグ修正サイクルの記録。
13 件の修正を fix/* ブランチに分割し、local に統合した。

## 作業フロー

1. 並列 read-only 監査サブエージェントでコードを精査
2. メインセッションで候補を `nix-instantiate --strict --eval --json` の再現テストで検証
   （偽陽性 16 件以上を棄却）
3. 実装サブエージェントが topic ブランチ上で修正・単体確認コマンド実行
4. メインセッションで diff を目視レビュー（``${src}`` エスケープバグ等を検出）
5. local に merge → 統合テスト実施

## 統合テスト

```sh
# 単体テスト（純粋評価、ビルドなし）
shopt -s globstar nullglob
nix-instantiate --strict --eval --json pkgs/build-support/**/test*.nix | jq

# 統合テスト（実ビルド）
nix develop -c just local-update-flake
nix develop -c just test
# magit 等の実パッケージと home-manager generation が完走し
# emacs -batch -l consult で終わることを確認
```

> **注意**: 統合テスト実行後、`test/flake.lock` と `test/lock/*` が更新される
> （lock スクリプトが `git add` するものも含む）。
> 終了後は `git restore --staged --worktree test/` で戻すこと。

## ラウンド 1：初期監査（9 件）

### fix/lock-version-error-message

**問題**: エラーパスで整数値を文字列補間しようとしてクラッシュ。
エラーメッセージが一度も表示されなかった。

**修正**: 補間前に `toString` を挟む。

**PR の売りは「現在の実害」でなく「将来の診断品質」（2026-07-01）**: 現行 Nix は
flake.lock を version 7 で書くので `else` 分岐は通常踏まれない。価値は「次に Nix が
schema version を上げた瞬間、全利用者がこの分岐に入り、本来の
`Unsupported flake.lock version N` でなく `cannot coerce an integer to a string: N`
を食う」点。**壊れた診断は診断なしより悪い**という枠付けで送付。→ **PR #222**。

---

### fix/write-lock-git-check

**問題**: `write-lock-2.bash` の git チェックが3つの理由で完全に無効化されていた。

1. `git-rev-parse` → `git rev-parse`（タイポ。not found エラーは `2>/dev/null` に吸われ、チェックは常に素通りだった）
2. 条件が反転（エラー時に続行、成功時に停止）
3. `exit 1` なし（停止しない）

**修正**: コマンド名修正 + 条件反転 + `exit 1` 追加。

**実害はコールドパス限定（2026-07-01 再調査）**: このスクリプトは `generateLockDir` /
`writerScript` 経由でしか通らない。実運用の `.#lock` / `.#update`（`makeApps` →
`asAppWritingToRelativeDir` → `write-lock-1.nix`）は別ライタで、`generateLockDir` は
`makeApps` に未配線・既知消費者（akirak/fenril の emacs-config）とも未使用。
通常運用は出力先の親が常に work-tree 内なので新旧同一。差が出るのは「親が work-tree 外」
での実行時のみ（旧＝黙って後段の `git add` で崩れる、新＝即 `exit 1`）。
なお `git-rev-parse`（ダッシュ形式）は「実在するが `libexec/git-core` が PATH に無いため
通常解決されない」旧サブコマンド実行ファイルで、「タイポ」よりこの表現が正確。
→ **PR #221** で送付。本文末で `generateLockDir` の維持意向を質問（[[Upstream PR Plan]]）。

---

### fix/tonix-attr-name-regex

**問題**: `toNix` の attr 名判定の正規表現が継続文字クラスに `+`（1回以上）を
使っており全体で2文字以上を要求していたため、`a` のような1文字の attr 名が
不要にクォートされていた。

**修正**: 継続文字クラスの量指定子を `[a-zA-Z_][-a-zA-Z0-9_']+` → `[a-zA-Z_][-a-zA-Z0-9_']*` に変更（`+` → `*`）。

---

### fix/comp-native-pre-emacs30

**問題**: `(require 'comp-run)` は Emacs 30+ で追加された機能。
upstream commit `3aeeae4` が issue #161 の修正でこれを導入したが、Emacs 28/29 でリグレッション。

**修正**: `(unless (require 'comp-run nil t) (require 'comp))` でフォールバック。

---

### fix/parse-use-package-edge-cases

**問題**: `plistGet` の `elemAt` が、`(:disabled)` のような末尾の孤立キーワード
（値なし）で out-of-bounds クラッシュ。また `:ensure-system-package ()` で
`head []` クラッシュ。

**修正**: plistGet で要素数を確認してから `elemAt`；空リストのガード追加。

---

### fix/parse-setup-non-list-forms

**問題**: `parseSetup` でベアアトム（リストでないトップレベルフォーム）が来ると
`head` に非リストを渡してクラッシュ。

**修正**: `isList` でガード。

---

### fix/parse-headers-continuation

**問題**: Emacs ヘッダ継続行のパース中、`;;` のみの行や空白のみの行で `head null` クラッシュ。
upstream issue #204（shell-maker）と同種の非準拠ヘッダ入力。
（メンテナは「非準拠ヘッダは*サポートしない*」と明言しているが、
クラッシュしないようにすることは別問題。）

**修正**: 継続停止条件をコメント行以外へ変更。クラッシュはしなくなった。

---

### fix/gitmodules-single-char-name

**問題**: `.gitmodules` のサブモジュール名解析が `[^_][^.]+` と継続部分に
`+`（1回以上）を使い全体で2文字以上を要求していたため、1文字名（例: `e`）が
サイレントに消えていた。

**修正**: `[^.]*` に変更。

---

### fix/elpa-test-file-filter

**問題**: 2つのバグ。

1. パス全体に対するマッチだったため、`lisp/test.el` のようにハイフンを含まない
   ディレクトリ下のテストファイルが素通りしていた。
2. `"\."` という Nix ダブルクォート文字列内の正規表現はただの `.` — バックスラッシュが
   エスケープ処理されて消える（→ [[Nix Regex and String Gotchas]]）。

**修正**: ベース名でフィルタする実装に変更 + `"\\."` に修正。

---

## ラウンド 2：データフロー監査（4 件）

### fix/lock-optional-version

**問題**: `Version:` ヘッダのないパッケージは `data/default.nix` の `filterAttrs` で
`version` フィールドが除去される。その後 `lock/default.nix` の `lib.getAttrs`
（archive レジストリ使用時）と `inherit`（`persistMetadata` 有効時）がクラッシュし、
該当構成ではロック生成が失敗。

**関連**: upstream DRAFT PR #201（archive registry 廃止）の `archiveLockData` hunk と
干渉する可能性あり。`packageMetadata` hunk は独立して有効。

**修正**: `version` が存在しないことを許容するように `lock/default.nix` を修正。

---

### fix/emacs-builtin-libraries

**問題**: `lib.emacsBuiltinLibraries` が完全に呼び出し不能。
スタイル整理コミット `db3c0b0` が `@args`-forwarded の引数
（`stdenv`、`ripgrep`、`emacs`）を「未使用」として削除したが、実際には使われていた。

**修正（手元ブランチ）**: 削除された引数を復元。

**ただし実害はない**: この関数は `flake.nix` の `lib` 経由で公開される experimental API
（初出 `97fa151`）だが、`git grep emacsBuiltinLibraries` は定義以外にヒットせず、
実消費者（emacs-config）でも未使用。実ビルドの `builtinLibraries` は
`pkgs/emacs/default.nix` の `callPackage ./builtins.nix {}` という別経路（健全）を通るため、
壊れた `lib` ラッパーは踏まれない。`builtins.nix` 自体は生きている。

**方針**: 重複した未使用 API を「直す」より「消す」が筋と判断し、修正 PR を送らず
**issue #220** で削除を提案（2026-07-01 起票、返答待ち）。→ [[Upstream PR Plan]]

---

### fix/write-lock-touch-only-emitted-files

**問題**: `nix run .#update` の初回実行が、実際には emitted しないファイル
（空の無効な `flake.nix`）を事前作成してステージしていた。

**修正**: 実際に emitted されるファイルのみを事前作成するように変更。

---

### fix/find-from-pinned-error

**問題**: `_impure` に存在しないパッケージにアクセスすると、
意図した `throw` に到達する前に生の「属性なし」エラーが出ていた。

**修正**: 属性の存在チェックを追加し、意図したエラーパスに誘導。

---

## upstream との関係

| 修正 | PR 化の優先度 | 備考 |
|---|---|---|
| fix/write-lock-git-check | 低 | チェックは死んでいるが実害はコールドパス（`generateLockDir`）限定。PR #221 送付済み |
| fix/lock-optional-version | 高 | ただし PR #201 と調整が必要 |
| fix/emacs-builtin-libraries | — | experimental API が呼び出し不能だが未使用。issue #220 で削除提案（PR 保留） |
| fix/comp-native-pre-emacs30 | 高 | Emacs 28/29 ユーザーへのリグレッション |
| fix/parse-use-package-edge-cases | 中 | エッジケース |
| その他 | 中〜低 | バグではあるが重篤度は低い |

偽陽性（バグに見えたが実はバグでないもの）の一覧 → [[Audit False Positives]]
