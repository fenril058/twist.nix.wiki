# Consuming from emacs-config

実際の Emacs 設定は `~/ghq/github.com/fenril058/emacs-config`（独立した flake）。
home-manager から **GitHub 経由**で参照されている。これが twist の本当の消費者。

## 依存している twist API（4点だけ）

twist の API が「不安定」でも、emacs-config が実際に使うのはこの4点だけ。更新時はここを確認すれば足りる。

- `twist.homeModules.emacs-twist` — home-manager モジュール
- `twist.lib.makeEnv` — 本体（`registries`, `initParser` を渡す）
- `twist.lib.parseSetup` — **setup.el** パーサ（use-package ではない）
- `package.makeApps { lockDirName = "lock"; }`

さらにエコシステムにも依存: `emacs-twist/overrides`（twistScope、vterm 用）、`emacs-twist/org-babel`。
→ hard-fork は「複数リポジトリを丸ごと面倒見る」ことを意味する。

> **注意（overrides）**: `twist-overrides` input は現在、本家 `github:emacs-twist/overrides`
> を直接参照しており、フォーク（fenril058/overrides）は未消費。フォーク側の修正を
> 実機に届けるには、input を `github:fenril058/overrides/local` に切り替えること。

> **注意（デスクトップエントリ）**: HM モジュールは非 Darwin で desktop item を
> 作るため、emacs-config 側の `xdg.desktopEntries.emacs-nix` と二重になっていた。
> 2026-06-13 に twist へ `desktopItem.enable` トグルを追加し（`fix/home-manager-desktop-item-toggle`、
> [[Upstream PR Plan]] 参照）、home-module.nix で `programs.emacs-twist.desktopItem.enable = false`
> として自前のエントリだけを残すようにした。`xdg.desktopEntries` も生成先は
> `~/.nix-profile/share/applications/` で、モジュールの `makeDesktopItem` 版と
> 出力される `.desktop` は実質同等。HM 設定の中では `xdg.desktopEntries` の方が流儀。

## fork local を参照する（option B）

emacs-config の `flake.nix`:

```nix
# 本家:   twist.url = "github:emacs-twist/twist.nix";
twist.url = "github:fenril058/twist.nix/local";
```

再ピン:

```sh
cd ~/ghq/github.com/fenril058/emacs-config
nix flake update twist          # local の現 rev を flake.lock に固定
nix flake show                  # 評価確認
nix build .#packages.x86_64-linux.default --dry-run   # 深い評価確認
```

> **注意**: `local` を `origin`（フォーク）に push していないと
> `github:fenril058/twist.nix/local` は解決できない。修正のたびに
> twist.nix の local を push すること。

## 実機に反映させるには

home-manager は emacs-config を GitHub から取得するので、**emacs-config を commit & push**
しないとローカル変更は届かない:

```sh
git -C ~/ghq/github.com/fenril058/emacs-config commit -am "..."
git -C ~/ghq/github.com/fenril058/emacs-config push
# その後 home-manager rebuild
```

## 更新フロー（まとめ）

1. twist.nix `local` にコミット → `git push origin local`
2. emacs-config で `nix flake update twist`
3. ビルド確認（dry-run / 実ビルド）
4. emacs-config を commit / push
5. home-manager rebuild

## 品質/API ヘッジ

- twist は flake.lock でピン。更新は `nix flake update twist` を**意図的に**実行し、
  **ビルドが通ってからコミット**。
- 明確なバグは本家へ PR して local 差分を縮小（→ [[Fork and Branch Model]]）。
