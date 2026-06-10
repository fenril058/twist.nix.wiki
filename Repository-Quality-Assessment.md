# Repository Quality Assessment

2026-06-10 時点で本体（master == upstream/master）を精査した結果。

## 総評

欠点は「**polish / docs / alpha 安定性**」の問題であって、「コアロジックが信頼できない」では
ない。土台は健全で、実際に 20+ パッケージ構成 + native compile + home-manager まで
**実ビルドで完走**することを確認済み（→ [[Build Notes and Gotchas]]）。

| 良い点 | 気になる点 |
|---|---|
| 構造が明快（`lib` / `pkgs/emacs/build` / `data` / `lock` / `wrapper` の分離） | 自称 *alpha*、README 自身が「API 不安定」「ドキュメント貧弱」と明言 |
| ソースビルド + 個別 version lock という独自価値 | ドキュメント実体がほぼ無い（`doc/*.info` 数行、本体は未マージ branch） |
| テスト（unit + smoke）、CI マトリクス（ubuntu+macos）、dependabot、action SHA ピン | 周辺の磨き込み不足（下記バグ群） |
| 上流が活発（最近のコミット、複数 branch、deepwiki） | 実質ワンメンテナ体制（bus factor） |

## 見つかったバグ／改善点（2026-06-10）

develop に修正を入れ、本家へ出せる topic ブランチも用意済み。

| 項目 | 内容 | 対応ブランチ |
|---|---|---|
| template 欠落 | `flake.nix` の `templates.default` が指す `./template` が存在せず `nix flake init -t` / `flake check` が壊れる | `fix/template`（実体追加） |
| flake.lock 欠落 | トップレベルに `flake.lock` が無く、`elisp-helpers` 入力が非再現 | develop限定（`build: commit top-level flake.lock`） |
| emacsclient default 欠落 | home-manager の `emacsclient.enable` にデフォルトが無く、未設定で評価エラー | `fix/emacsclient-default` |
| 非推奨 `lib.mdDoc` | nixpkgs 23.11 以降 no-op。`manifestFileName` の description にバッククォート閉じ忘れも | `fix/home-manager-docs` |
| CI のテスト取りこぼし | `unit-test.yml` の `pkgs/build-support/**/test*.nix` が globstar 無効で 1 階層しか拾わず、`testGitUrlToAttrs.nix` / `testToNix.nix` が未実行だった | `fix/ci-unit-test-glob` |
| `abort` → `throw` | registries 必須エラーが `builtins.abort`（uncatchable）。`throw` が適切 | develop限定 |

## あえて手を付けていない懸念

- **リポジトリ全体のフォーマット統一**（treefmt 等）… develop を master に rebase し続ける
  前提では、一括整形は毎回 rebase 衝突を生むので見送り。周囲のスタイルに合わせる。
- **`config` オプションの型強化**（home-manager.nix の手書き `check`）… `config = emacs`
  （derivation）を受ける設計で submodule 化は破壊リスクが高く利得不明確。据え置き。
- **CI の secret / `emacs-twist/internal` 依存** … fork 固有で本家に出すものではない。

## コアに残る「未解明」マーカー（作り直しが割に合わない証拠）

- `pkgs/emacs/data/inventory/elpa.nix`: `# FIXME: I don't exactly understand how the specs of ELPA work.`
- `pkgs/emacs/lock/default.nix`: `# HACK: Use sed to convert JSON to Nix`
- `pkgs/emacs/data/package.nix`: MELPA のバージョニング方式に関する TODO
