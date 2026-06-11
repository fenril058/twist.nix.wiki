# fenril058/twist.nix Wiki

`emacs-twist/twist.nix` の個人フォーク。ソースベースで Emacs Lisp パッケージ／設定を
ビルドする Nix ライブラリで、MELPA/ELPA の recipe から upstream Git を直接ビルドし、
`flake.lock` でパッケージ単位のバージョンを固定できる（straight.el 的運用）。

- 公開 API: `lib.makeEnv`、`lib.buildElispPackage`、`lib.parseUsePackages` など
  （flake の `lib` 出力。overlay ベースの `emacsTwist` API は非推奨）
- フォーク運用（master=本家ミラー / local=統合 / topic=PR 単位）と、
  このフォークを使い続ける理由は [[Fork and Branch Model]] と CLAUDE.md 参照

## ページ

- [[Repository Quality Assessment]] — 品質の正直な評価と、2026-06 バグ修正サイクルの結果
- [[Fork and Branch Model]] — master/local/topic の運用と本家追従手順（2026-06-11 に develop→local へリネーム）
- [[Build Notes and Gotchas]] — ビルド検証結果・magit×Emacs31・lock 再生成の罠
- [[Consuming from emacs-config]] — 実設定(emacs-config)からの参照方法と更新フロー
- [[Documentation State and Plan]] — 本体ドキュメントの現状監査と改善プラン（死んだ doc 枝のサルベージ）
- [[Bugfix Cycle 2026-06]] — 2026-06 バグ修正サイクル：13件の修正内容・検証手順・PR 参照
- [[Audit False Positives]] — バグに見えて実はバグでないもの一覧（修正しないこと）
- [[Nix Regex and String Gotchas]] — Nix の文字列・正規表現でハマりやすいポイント集
- [[Upstream PR Plan]] — 本家への PR 送付計画（順序・依存関係・送付済み状況）
