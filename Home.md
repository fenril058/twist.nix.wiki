# fenril058/twist.nix Wiki

`emacs-twist/twist.nix` の個人フォーク。本家を追従しつつ、自分用の修正と運用知見をまとめる場所。

twist.nix は **ソースベースで Emacs Lisp パッケージ／設定をビルドする Nix ライブラリ**で、
MELPA/ELPA の recipe から upstream Git を直接ビルドし、`flake.lock` でパッケージ単位の
バージョンを固定できる（straight.el 的運用）。

## なぜこのフォークを使い続けるか（結論）

- **twist 一択**。ソースビルド＋パッケージ単位 version lock は `emacs-overlay` では代替不可。
- **作り直しは割に合わない**。MELPA/ELPA 形式・archive-contents・emacsmirror gitmodules・
  native-comp・IFD 回避といった「踏んで得た知識」が大量に埋まっている。
- **hard-fork も割に合わない**。一番つらいのは「動く標的」の保守（magit が Emacs 31 で壊れる、
  ELPA ハッシュが日々変わる）。これは上流に吸収させたい部分。
- → **master=本家ミラー / local=自分の修正 / topic=PR 単位**という運用が最適解。

## ページ

- [[Repository Quality Assessment]] — 品質の正直な評価と、2026-06 バグ修正サイクルの結果
- [[Fork and Branch Model]] — master/local/topic の運用と本家追従手順（2026-06-11 に develop→local へリネーム）
- [[Build Notes and Gotchas]] — ビルド検証結果・magit×Emacs31・lock 再生成の罠
- [[Consuming from emacs-config]] — 実設定(emacs-config)からの参照方法と更新フロー
- [[Documentation State and Plan]] — 本体ドキュメントの現状監査と改善プラン（死んだ doc 枝のサルベージ）
- [[Bugfix Cycle 2026-06]] — 2026-06 バグ修正サイクル：13件の修正内容・検証手順・PR 参照
- [[Audit False Positives]] — バグに見えて実はバグでないもの一覧（修正しないこと）
- [[Nix Regex and String Gotchas]] — Nix の文字列・正規表現でハマりやすいポイント集
