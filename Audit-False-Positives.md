# Audit False Positives

2026-06-11 のバグ監査で「バグに見えたが実はバグでない」と判定したもの。
修正しないこと。

## plain `emacs` バイナリがラップされていない？

**見た目**: wrapper.nix が `emacs-VERSION` だけをラップし、`emacs` シムがラップ前の
バイナリを指すように見える。

**実態**: nixpkgs の emacs パッケージは `bin/emacs -> emacs-VERSION` を
**相対シンボリックリンク**として出荷する。`lndir` は相対シンボリックリンクをそのまま
複製するため、`$out/bin/emacs` は `$out/bin/emacs-VERSION`（= ラップ済みバイナリ）に
解決される。問題なし。

---

## `EMACSLOADPATH` / `EMACSNATIVELOADPATH` の末尾コロン

**見た目**: 環境変数の末尾に `:` がついており、空エントリが生じているように見える。

**実態**: Emacs の仕様で、`EMACSLOADPATH` の空エントリはデフォルトのロードパスを
その位置に挿入することを意味する（意図的な動作）。

---

## `comp-files-queue` が Emacs 30 でリネームされた？

**見た目**: `comp-files-queue` を参照するコードが Emacs 30 でエラーになるように見える。

**実態**: Emacs 30.2 時点で `comp-files-queue` はまだ公開変数。
リネームされたのは `comp-async-runnings` → `comp--async-runnings` のみ。

---

## `elpa.nix` の ignored-files グロブがパス全体にアンカーされている

**見た目**: グロブがパスのベース名ではなくフルパスにマッチするように書かれており、
誤りに見える。

**実態**: upstream の `elpa-admin` シェルグロブの意味論と一致する（フルパスアンカー）。
ベース名マッチングに変えると意味が変わってしまう。

---

## `parsePkg` で `summary` が欠落する可能性？

**見た目**: `packageDesc.summary` が存在しない場合がありうるように見える。

**実態**: `parsePkg` は `list` が短すぎる場合に早期 `throw` するため、
`summary` に到達した時点では必ず存在が保証される。

---

## まとめ

以上 5 項目はコード品質上正当な実装であり、修正は不要。

これらを「直す」と実際に動作が壊れるか、意味論的に誤った実装になる。

→ 実際に修正した 13 件の詳細は [[Bugfix Cycle 2026-06]] 参照。
