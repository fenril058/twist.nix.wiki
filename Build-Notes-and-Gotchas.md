# Build Notes and Gotchas

2026-06-10 に develop を実ビルド検証したときの知見。

## 検証結果（develop）

| 検証 | 結果 |
|---|---|
| 単体テスト `pkgs/build-support/**/test*.nix`（5本） | 全て `[]`（失敗なし） |
| `nix build .#emacs-wrapper`（空config・wrapper.nix 実ビルド） | ✅ → 起動 `GNU Emacs 31.0.50` |
| `nix flake show`（template 含む） | ✅ `templates.default` 解決 |
| home-manager フル構成（emacs-30-2） | ✅ magit 含む全パッケージ + native compile + generation 完走、`my-emacs -batch -l consult` OK |

## ⚠️ magit-4.3.0 × Emacs 31 snapshot は壊れる

emacs-ci の `emacs-snapshot`（31.0.50）で magit-4.3.0 がバイトコンパイル失敗:

```
magit.el:63:11: Error: Symbol's value as variable is void: magit-auto-revert-mode
magit-transient.el: Warning: `if-let' is an obsolete macro (as of 31.1); use `if-let*'
```

- 原因は最新 magit と先行 Emacs 31 の非互換（twist/magit 側の環境依存）。**フォークの変更とは無関係**。
- **回避**: 安定版 Emacs を使う。`emacs-ci` の `emacs-30-2` で magit 含め全て通った。
  test では overlay の `emacsPackage = emacs-ci.packages.${system}.emacs-snapshot;` を
  `emacs-30-2` に差し替えると検証できる（Emacs を変えたら lock 再生成が必要）。

## ⚠️ lock 再生成と archive.lock の narHash ドリフト

`gnu-elpa-archive`（`d12frosted/elpa-mirror` の `archive-contents`）は **日次更新される動く標的**。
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
nix build .#emacs-wrapper --accept-flake-config   # emacs-ci cachix を使うため必須
```

## IFD 回避関連オプション（makeEnv）

- `persistMetadata` … メタデータを lock ディレクトリに保存し IFD を避ける
- `defaultMainIsAscii` … 主ファイルが ASCII 前提（非 ASCII を含むと `readFile` で失敗しうる）
