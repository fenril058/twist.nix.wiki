# Upstream PR Plan

2026-06 バグ修正サイクル（→ [[Bugfix Cycle 2026-06]]）の成果を本家に送る計画。
ワンメンテナ（akirak）のリポジトリなので、**一度に 3〜4 件まで、返答を見てから
次のウェーブ**を原則とする。修正内容・再現コマンドの材料は [[Bugfix Cycle 2026-06]] 参照。

## 送付済み・マージ済み

| PR | ブランチ | 状態 |
|---|---|---|
| twist.nix #216 | `fix/home-manager-docs` | ✅ 2026-06-11 マージ済み |
| twist.nix #217 | `fix/ci-unit-test-glob` | ✅ 2026-06-11 マージ済み（形変更あり） |
| twist.nix #218 | `fix/comp-native-pre-emacs30` | ✅ 2026-06-14 マージ済み |
| twist.nix #221 | `fix/write-lock-git-check` | ✅ 2026-07-01 マージ済み |
| twist.nix #222 | `fix/lock-version-error-message` | ✅ 2026-07-01 マージ済み |
| org-babel #9 | `fix/params-empty-quoted-value` | ✅ 2026-06-11 マージ済み |

**#221 の枠付け（#220 で得た知見の再適用）**: 当初は「死んだ安全チェック＝重大」
として送る想定だったが、調査の結果 **実害はコールドパス限定**と判明。修正対象
`write-lock-2.bash` は `generateLockDir` / `writerScript` 経由でしか通らず、実運用の
`.#lock` / `.#update`（`makeApps` → `asAppWritingToRelativeDir` → `write-lock-1.nix`）は
別ライタを使う。`generateLockDir` は `makeApps` に配線されておらず、akirak/emacs-config
（API 作者本人）・fenril058/emacs-config とも未使用（CI/justfile は `.#lock` / `.#update`）。
よって #220 同様「未使用 API では」の疑いがあるが、こちらは (1) akirak が意図的に追加した
公開 API（`cde4ce6 "Add a new API to generate fresh lock files"`）、(2) `doc` に相棒オプション
`postCommandOnGeneratingLockDir` 記載あり、という点で #220（事故で壊れた experimental）と
異なる。削除は主張せず、**2 行の正しさ修正 PR を出し、本文末で `generateLockDir` の維持意向を質問**した。

**2026-07-01 決着**: akirak は **`generateLockDir` を維持**すると回答（設定リポジトリごとに
複数の lock ディレクトリを扱う場面が必要なため）。バグは内部利用のみで表面化しなかったと
コメントしつつ、2 行修正をそのままマージ。判断は fix 側に確定（retire は取らず）。

## 削除同意済み・PR 待ち

| Issue | 関連ブランチ | 状態 |
|---|---|---|
| twist.nix #220 | `fix/emacs-builtin-libraries`（→ 削除 PR に転用） | 🟢 2026-07-01 akirak が削除同意、削除 PR 送付待ち |

**#220 の方針**: 当初は `fix/emacs-builtin-libraries`（削除された引数を復元する修正 PR）
を送る予定だったが、再考の結果 **PR ではなく issue で「削除」を提案**した。
`lib.emacsBuiltinLibraries` は (1) `db3c0b0` 以来 master で壊れたまま（呼べば即エラー）、
(2) `git grep` で定義以外に呼び出しなし、(3) 初出 `97fa151` で experimental 明記、
(4) `pkgs/emacs/default.nix` の `builtinLibraries`（`callPackage ./builtins.nix {}` 経由、
実ビルドが通る本線）とロジック重複。よって「直す」より「消す」が筋。

**2026-07-01 akirak 返答**: 削除に同意（[comment](https://github.com/emacs-twist/twist.nix/issues/220#issuecomment-4854192998)）。
唯一の外部利用元だった `emacs-twist/examples` は unmaintained のため archive する、
と表明。したがって手元の復元 PR は破棄し、**`lib.emacsBuiltinLibraries` を削除する PR**
を送る（本文で #220 を close する旨を明記）。

**#217 の形変更について**: 送付時は `shopt -s globstar nullglob` で実装していたが、
メンテナが `find -print0 | while IFS= read -r -d ''` スタイルに差し替えてマージした。
今後の shell スクリプト系 PR は `find` スタイルに揃える方が通りやすい。

**追従作業（2026-06-14 実施）**:
- twist.nix: master を `29c2a8f` まで ff、local を rebase（#216/#217 コミットはドロップ）
- org-babel: master を `e39a14e` まで ff、local を rebase（#9 コミットはドロップ）
- マージ済み topic ブランチをローカルから削除（origin 残あり）

## twist.nix

**Wave 2 — #221 / #222 マージ済み、#220 は削除 PR 待ち**

- ~~`fix/emacs-builtin-libraries`~~ — PR を送らず issue #220 で削除を提案。**akirak が削除同意**、
  削除 PR を送る段階（上記「削除同意済み・PR 待ち」参照）
- ~~`fix/write-lock-git-check`~~ — **PR #221 マージ済み**（上記「送付済み・マージ済み」参照）
- ~~`fix/lock-version-error-message`~~ — **PR #222 マージ済み**（上記「送付済み・マージ済み」参照）

**Wave 3 — パーサ堅牢化（全て回帰テスト付き）**

4. `fix/parse-headers-continuation` — **#204 を必ず引用**。「非準拠ヘッダをサポート
   しろではなく、クラッシュをやめるだけ」という枠付けがメンテナの close 判断と整合する
5. `fix/parse-use-package-edge-cases`
6. `fix/parse-setup-non-list-forms`
7. `fix/gitmodules-single-char-name`
8. `fix/elpa-test-file-filter`

**Wave 4 — lock 層（やや説明が必要）**

9. `fix/find-from-pinned-error`
10. `fix/write-lock-touch-only-emitted-files`
11. `fix/lock-optional-version` — **PR #201（archive 廃止 draft）との干渉を本文で明示**。
    「#201 が先に入るなら archiveLockData 側の hunk は落とす」と書いておく

**Wave 5 — 機能・ドキュメント（依存順あり、調整が必要なので最後）**

12. `fix/emacsclient-default`
13. `fix/home-manager-desktop-item-toggle` — HM モジュールが非 Darwin で
    desktop item を無条件にインストールしており、自前で `xdg.desktopEntries` を
    持つ利用者はランチャーに 2 つ表示され、モジュール側を抑止できなかった。
    `programs.emacs-twist.desktopItem.enable`（default true で現状維持）を追加。
    実害（重複）と回避策が一文で説明でき、diff も小さい。emacs-config で実利用
    （`desktopItem.enable = false`）して検証済み
14. `fix/template` — 閉済み issue #188 を引用（templates.default が宙ぶらりんの件）
15. `docs/readme` — Quickstart が `nix flake init -t` に言及するため **fix/template が先**
16. `docs/manual` — 表が `emacsclient.enable` の default=false を記載しているため
    **fix/emacsclient-default が先**。さらに**いきなり PR せず draft PR #16 にコメント
    して意向を聞くのが先**（README 自身が「#16 を API に自信がついたら作り直す」と
    書いており、メンテナ本人の作業領域のため）。`desktopItem.enable` 追加分も
    この表に 1 行足す必要がある

## elisp-helpers（Wave 2〜3 と並行可。同じメンテナなので全体量は絞る）

1. `fix/parse-cask-no-development` — development セクション無しは実世界で最頻の形式。最小規模で議論の余地なし
2. `fix/expand-files-empty-spec`
3. `fix/hg-url-prefix-regex`
4. `fix/parse-pkg-unquoted-requires`
5. `fix/gitlab-subgroup-repo` — 挙動変更を含むため最後
6. **未着手** — [twist.nix #225](https://github.com/emacs-twist/twist.nix/issues/225)
   （2026-07-13 報告、当方バックログには未収載の新規案件）。
   `elpa-packages` の `(embark-consult :url embark ...)` のようにパッケージシンボルで
   別エントリを指す `:url` を、`flakeRefAttrsFromElpaAttrs`（`elisp-helpers/lib/`）が
   解決せずに相対 Git URL として `fetchTree` に渡してしまい lock 生成が失敗する。
   `parseElpaPackages` も同じく elisp-helpers 側。twist.nix 側の呼び出し元は
   `pkgs/emacs/data/inventory/elpa.nix:96`。上記 5 件（Cask 解析・空 files 展開・
   hg URL 正規表現・pkg 解析・GitLab サブグループ）とはコードパスが独立。

## org-babel（同上）

1. `fix/headline-level-bare-star`
2. `fix/escape-language-names`
3. `fix/unescape-commas` — 「本家 org-babel-tangle との整合」という枠付けで
4. `fix/tangle-arg-untagged-blocks` — **挙動変更**なので最後。issue #6（tangleArg の
   リスト化要望）に `elem` で自然に拡張できる布石である旨を書くと、単なるバグ修正
   以上の価値が伝わる

## overrides

送付順は実害の大きさと diff の小ささを優先し、挙動変更を含むものを最後とする。

1. `fix/lsp-bridge-replace-vars` — **先行候補**。`pkgs.substituteAll` は 2025-05-23 に
   nixpkgs から削除済みで、lsp-bridge を含む構成は現行 nixpkgs で評価エラーになる。
   実害が明確で diff は最小規模。
2. `fix/overlay-nix-files-only` — `.nix` 以外ファイルのフィルタ追加と、
   `overrideScope'` → `overrideScope` のコメント更新（上流コミット d9e5636 との整合）。
3. `fix/jinx-host-platform` — クロスコンパイル時の `targetPlatform` → `hostPlatform` 修正。
   rime.nix との不整合解消という説明が添えやすい。
4. `fix/vterm-cmake-flags` — `cmake .. $cmakeFlags` への修正は `$cmakeFlags` を実際に
   渡す挙動変更を含む。これまで偶然ビルドが通っていた経緯（buildInputs の emacs 経由で
   `emacs-module.h` が見つかっていた）を PR 本文で説明し、最後に送る。

## PR 本文の作法

- 各 PR に「再現ワンライナー（`nix-instantiate --eval --expr ...`）+ 追加したテスト名」を
  入れる。このプロジェクトの規模ならセルフレビューだけでマージ判断できる
- タイトルはリポジトリ慣習の conventional commits（`fix: ...` / `fix(ci): ...`）
- 関連 issue / 原因コミットを必ず参照する（上の各項目に記載）
