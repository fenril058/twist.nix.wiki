# Build Notes and Gotchas

2026-06-10 に local を実ビルド検証したときの知見。

## ⚠️ `doc/.#generate-info` が壊れている（.info 再生成）

`doc/flake.nix` の `generate-info` アプリ（org→texi→info）は、ピンした emacs-ci
（2021-11 の rev）の `package-keyring.gpg` の **fixed-output ハッシュがドリフト**して
emacs-snapshot がビルドできず失敗する（これも外部データの変化で時間とともに壊れた例。
2026-06-11 に再現を確認:
`hash mismatch in fixed-output derivation '...package-keyring.gpg.drv'`）。`.info` を再生成したいときは doc flake を使わず、
nixpkgs の emacs + texinfo で直接エクスポートするのが手っ取り早い:

```sh
cd doc
nix shell nixpkgs#emacs nixpkgs#texinfo --command bash -c '
  emacs -Q --batch -l ox-texinfo \
    --eval "(progn (find-file \"emacs-twist.org\") (org-texinfo-export-to-texinfo))"
  makeinfo --no-split emacs-twist.texi -o emacs-twist.info'
```

`wrapper.nix` が組み込むのは生成済みの `doc/emacs-twist.info` なので、`emacs-twist.org`
を編集したら **必ず .info を再生成**しないと、`C-h i` のマニュアルが古いまま。

## 検証結果（local）

| 検証 | 結果 |
|---|---|
| 単体テスト `pkgs/build-support/**/test*.nix`（5本） | 全て `[]`（失敗なし） |
| `nix build .#emacs-wrapper`（空config・wrapper.nix 実ビルド） | ✅ → 起動 `GNU Emacs 31.0.50` |
| `nix flake show`（template 含む） | ✅ `templates.default` 解決 |
| home-manager フル構成（emacs-30-2） | ✅ magit 含む全パッケージ + native compile + generation 完走、`my-emacs -batch -l consult` OK |

## ⚠️ magit-4.3.0 × Emacs 31 snapshot は壊れる（→ 4.5.0 で解消済み）

emacs-ci の `emacs-snapshot`（31.0.50）で magit-4.3.0 がバイトコンパイル失敗:

```
magit.el:63:11: Error: Symbol's value as variable is void: magit-auto-revert-mode
magit-transient.el: Warning: `if-let' is an obsolete macro (as of 31.1); use `if-let*'
```

- 原因は最新 magit と先行 Emacs 31 の非互換（twist/magit 側の環境依存）。**フォークの変更とは無関係**。
- **追記 (2026-06-11)**: lock 再生成後の magit-4.5.0 は emacs-snapshot（31.0.50）で
  ビルド成功（統合テスト `just test` で確認）。一過性の非互換だった。
  「snapshot 追従では数日単位でこの種の破損と修復が起きる」事例として残す。
- **回避**: 安定版 Emacs を使う。`emacs-ci` の `emacs-30-2` で magit 含め全て通った。
  test では overlay の `emacsPackage = emacs-ci.packages.${system}.emacs-snapshot;` を
  `emacs-30-2` に差し替えると検証できる（Emacs を変えたら lock 再生成が必要）。

## ⚠️ lock 再生成と archive.lock の narHash ドリフト

`gnu-elpa-archive`（`d12frosted/elpa-mirror` の `archive-contents`）は **日次で更新されるため、ピンしたハッシュがすぐ古くなる**。
`test/lock` に記録した narHash が古くなると `.#update` / `.#lock` / dry-build が
`mismatch in field 'narHash'` で落ちる。

- **直し方**: 個別入力ではなく**全入力を更新**して再ピンする（CI の `local-update-flake` と同じ）:
  ```sh
  cd test
  nix flake update --override-input twist "path:$(readlink -f ..)"
  nix run .#update --impure   # archive.lock 更新
  nix run .#lock   --impure   # flake.nix/flake.lock 再生成
  ```
- `twist` 入力だけ更新しても archive の古いハッシュは直らない点に注意。

## CI のシェル glob 注意

GitHub Actions の `run:` の bash は **globstar が無効**。`**` は1階層しか展開しないので、
再帰させたいなら明示が必要:

```sh
shopt -s globstar nullglob
nix-instantiate --strict --eval --json pkgs/build-support/**/test*.nix | jq
```

（zsh はデフォルトで `**` 再帰。手元 zsh と CI bash で挙動が違う点に注意。）

## ローカル twist を test に差し込む

```sh
cd test
nix flake update twist --override-input twist "path:$(readlink -f ..)"
nix build .#emacs-wrapper --accept-flake-config   # 推奨: 無いと emacs-ci の cachix を使えず Emacs 自体をソースビルドする羽目になる
```

## IFD 回避関連オプション（makeEnv）

IFD（import-from-derivation）とは、**Nix の評価中に派生物（derivation）のビルド結果を
読み込むこと**。twist は各パッケージの依存関係を知るために、フェッチしたソースの
elisp ヘッダ（`Package-Requires:` 等）を評価時に読む必要があり、ここで IFD が発生する。
IFD があると評価がビルド待ちで遅くなり、IFD を禁止した環境
（`allow-import-from-derivation = false`）では評価自体が失敗するため、
避けるためのオプションが用意されている:

- `persistMetadata` … パッケージのメタデータを lock ディレクトリの `metadata.json` に
  保存し、次回以降の評価でソースを読まずに済ませる
- `defaultMainIsAscii` … 主ファイルが ASCII のみと仮定して純粋評価で読む
  （実際には非 ASCII を含むパッケージもあり、その場合 `builtins.readFile` が失敗しうる）
