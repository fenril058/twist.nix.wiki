# Repository Quality Assessment

2026-06-10〜11 に本体（master == upstream/master）を精査し、13 件のバグを発見・修正した結果。

## 総評

欠点は「**polish / docs / alpha 安定性**」の問題であって、「コアロジックが信頼できない」では
ない。土台は健全で、実際に 20+ パッケージ構成 + native compile + home-manager まで
**実ビルドで完走**することを確認済み（→ [[Build Notes and Gotchas]]）。

しかし 2026-06 の詳細監査（並列 read-only サブエージェント + nix-instantiate 再現）で
**13 件の修正可能なバグ**が見つかった。評価を中断させるクラッシュ（条件付きのロック生成失敗、
呼び出し不能な公開 API）も含むが、大半はエッジケース入力で顕在化するもの。
いずれも fix/* ブランチで修正し local に統合済み（→ [[Bugfix Cycle 2026-06]]）。

| 良い点 | 気になる点 |
|---|---|
| 構造が明快（`lib` / `pkgs/emacs/build` / `data` / `lock` / `wrapper` の分離） | 自称 *alpha*、README 自身が「API 不安定」「ドキュメント貧弱」と明言 |
| ソースビルド + 個別 version lock という独自価値 | ドキュメント実体がほぼ無い（`doc/emacs-twist.info` は 36 行、本体は未マージの上流 PR #16） |
| テスト（unit + smoke）、CI マトリクス（ubuntu+macos）、dependabot、action SHA ピン | 周辺の磨き込み不足（詳細は下記） |
| 上流が活発（最近のコミット、複数 branch、deepwiki） | 実質ワンメンテナ体制（bus factor） |

## 見つかったバグ（2026-06-10〜11、fix/* ブランチで修正済み）

詳細・修正内容・検証コマンドは [[Bugfix Cycle 2026-06]] 参照。

**ラウンド 1（初期監査）**

| 項目 | 影響 |
|---|---|
| `fix/lock-version-error-message` | エラー出力の int 補間クラッシュ |
| `fix/write-lock-git-check` | `write-lock-2.bash` の git チェックが完全に無効化されていた（typo＋条件反転＋exit 1 なし） |
| `fix/tonix-attr-name-regex` | 1文字の attr 名が不要にクォートされていた |
| `fix/comp-native-pre-emacs30` | `(require 'comp-run)` が Emacs 30+ 専用 — Emacs 28/29 でリグレッション |
| `fix/parse-use-package-edge-cases` | `:disabled` 等の末尾孤立キーワードで out-of-bounds クラッシュ |
| `fix/parse-setup-non-list-forms` | ベアアトムのトップレベルフォームでクラッシュ |
| `fix/parse-headers-continuation` | `;;` や空白のみの行で `head null` クラッシュ（非準拠ヘッダで壊れなくなった） |
| `fix/gitmodules-single-char-name` | 1文字のサブモジュール名がサイレントに消えていた |
| `fix/elpa-test-file-filter` | フルパスへのフィルタ適用ミス＋`"\."` のエスケープ欠落（→ [[Nix Regex and String Gotchas]]） |

**ラウンド 2（データフロー監査）**

| 項目 | 影響 |
|---|---|
| `fix/lock-optional-version` | `Version:` ヘッダなしパッケージがあると、archive レジストリ使用時または `persistMetadata` 有効時にロック生成がクラッシュ |
| `fix/emacs-builtin-libraries` | `lib.emacsBuiltinLibraries` が完全に呼び出し不能（スタイル整理コミットで引数が削除されていた） |
| `fix/write-lock-touch-only-emitted-files` | `nix run .#update` 初回実行で空の無効な `flake.nix` がステージされる |
| `fix/find-from-pinned-error` | `_impure` にないパッケージで、本来用意されたエラーメッセージの代わりに生の「属性なし」エラーが出ていた |

## 先行修正（2026-06-10 以前）

| 項目 | 内容 | ブランチ |
|---|---|---|
| template 欠落 | `flake.nix` の `templates.default` が指す `./template` が存在せず `nix flake init -t` が壊れる | `fix/template` |
| `flake.lock` 欠落 | トップレベルに `flake.lock` が無く、twist.nix 自身の開発・CI で入力が非再現（利用側は自分の flake.lock でピンされるため影響なし） | local 限定 |
| `emacsclient` デフォルト欠落 | home-manager の `emacsclient.enable` にデフォルトが無く評価エラー | `fix/emacsclient-default` |
| 非推奨 `lib.mdDoc` | nixpkgs 23.11 以降 no-op | `fix/home-manager-docs` |
| CI のテスト取りこぼし | `unit-test.yml` の globstar 無効で1階層しか拾わず | `fix/ci-unit-test-glob` |

## あえて手を付けていない懸念

- **リポジトリ全体のフォーマット統一**（treefmt 等）… local を master に rebase し続ける
  前提では、一括整形は毎回 rebase 衝突を生むので見送り。
- **`config` オプションの型強化**（home-manager.nix の手書き `check`）… 据え置き。
- **CI の secret / `emacs-twist/internal` 依存** … fork 固有で本家に出すものではない。

バグに「見えるが実はバグでない」ものの詳細は → [[Audit False Positives]]

## 判断保留中の既知問題

- `installInfo` グロブが `${ename}*.info` のため、`.texi` のベース名が ename と異なるパッケージで
  ビルド失敗。修正方針（`*.info` へ広げる vs nullglob-skip）の意味論的選択が必要。
- `buildInfo` が `$(find ...)` の出力をクォートなしでループ（スペース入りファイル名で壊れる）。
- 上流 open bug #149（`:renames` 空先でmagit-section が壊れる）— 将来の貢献候補。
- 上流 #209：`when`/`if` 内の `use-package` は `parseUsePackages` に見えない（既知の制限）。

## コアに残る「未解明」マーカー

- `pkgs/emacs/data/inventory/elpa.nix`: `# FIXME: I don't exactly understand how the specs of ELPA work.`
- `pkgs/emacs/lock/default.nix`: `# HACK: Use sed to convert JSON to Nix`
- `pkgs/emacs/data/package.nix`: MELPA のバージョニング方式に関する TODO
