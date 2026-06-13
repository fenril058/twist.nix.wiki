# Upstream PR Plan

2026-06 バグ修正サイクル（→ [[Bugfix Cycle 2026-06]]）の成果を本家に送る計画。
ワンメンテナ（akirak）のリポジトリなので、**一度に 3〜4 件まで、返答を見てから
次のウェーブ**を原則とする。修正内容・再現コマンドの材料は [[Bugfix Cycle 2026-06]] 参照。

## 送付済み・マージ済み

| PR | ブランチ | 状態 |
|---|---|---|
| twist.nix #216 | `fix/home-manager-docs` | ✅ 2026-06-11 マージ済み |
| twist.nix #217 | `fix/ci-unit-test-glob` | ✅ 2026-06-11 マージ済み（形変更あり） |
| org-babel #9 | `fix/params-empty-quoted-value` | ✅ 2026-06-11 マージ済み |

**#217 の形変更について**: 送付時は `shopt -s globstar nullglob` で実装していたが、
メンテナが `find -print0 | while IFS= read -r -d ''` スタイルに差し替えてマージした。
今後の shell スクリプト系 PR は `find` スタイルに揃える方が通りやすい。

**追従作業（2026-06-14 実施）**:
- twist.nix: master を `29c2a8f` まで ff、local を rebase（#216/#217 コミットはドロップ）
- org-babel: master を `e39a14e` まで ff、local を rebase（#9 コミットはドロップ）
- マージ済み topic ブランチをローカルから削除（origin 残あり）

## twist.nix

**Wave 2 — 先行 2 件への反応を見てから（実害が大きく diff が小さい 4 件）**

1. `fix/comp-native-pre-emacs30` — Emacs 28/29 への現役の退行。原因コミット
   `3aeeae4` と issue #161 を引用すればメンテナは即座に文脈を掴める
2. `fix/emacs-builtin-libraries` — 公開 API が呼び出し不能。原因コミット `db3c0b0` を引用
3. `fix/write-lock-git-check` — 死んでいる安全チェック。説明が一文で済む
4. `fix/lock-version-error-message` — 最小規模（2 行）

**Wave 3 — パーサ堅牢化（全て回帰テスト付き）**

5. `fix/parse-headers-continuation` — **#204 を必ず引用**。「非準拠ヘッダをサポート
   しろではなく、クラッシュをやめるだけ」という枠付けがメンテナの close 判断と整合する
6. `fix/parse-use-package-edge-cases`
7. `fix/parse-setup-non-list-forms`
8. `fix/gitmodules-single-char-name`
9. `fix/elpa-test-file-filter`

**Wave 4 — lock 層（やや説明が必要）**

10. `fix/find-from-pinned-error`
11. `fix/write-lock-touch-only-emitted-files`
12. `fix/lock-optional-version` — **PR #201（archive 廃止 draft）との干渉を本文で明示**。
    「#201 が先に入るなら archiveLockData 側の hunk は落とす」と書いておく

**Wave 5 — 機能・ドキュメント（依存順あり、調整が必要なので最後）**

13. `fix/emacsclient-default`
14. `fix/home-manager-desktop-item-toggle` — HM モジュールが非 Darwin で
    desktop item を無条件にインストールしており、自前で `xdg.desktopEntries` を
    持つ利用者はランチャーに 2 つ表示され、モジュール側を抑止できなかった。
    `programs.emacs-twist.desktopItem.enable`（default true で現状維持）を追加。
    実害（重複）と回避策が一文で説明でき、diff も小さい。emacs-config で実利用
    （`desktopItem.enable = false`）して検証済み
15. `fix/template` — 閉済み issue #188 を引用（templates.default が宙ぶらりんの件）
16. `docs/readme` — Quickstart が `nix flake init -t` に言及するため **fix/template が先**
17. `docs/manual` — 表が `emacsclient.enable` の default=false を記載しているため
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

## org-babel（同上）

1. `fix/params-empty-quoted-value` — 最小規模で議論の余地なし
2. `fix/headline-level-bare-star`
3. `fix/escape-language-names`
4. `fix/unescape-commas` — 「本家 org-babel-tangle との整合」という枠付けで
5. `fix/tangle-arg-untagged-blocks` — **挙動変更**なので最後。issue #6（tangleArg の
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
