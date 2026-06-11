# Upstream PR Plan

2026-06 バグ修正サイクル（→ [[Bugfix Cycle 2026-06]]）の成果を本家に送る計画。
ワンメンテナ（akirak）のリポジトリなので、**一度に 3〜4 件まで、返答を見てから
次のウェーブ**を原則とする。修正内容・再現コマンドの材料は [[Bugfix Cycle 2026-06]] 参照。

## 送付済み（先行 2 件）

| PR | ブランチ | 状態 |
|---|---|---|
| twist.nix #217 | `fix/ci-unit-test-glob` | 2026-06-11 送付 |
| twist.nix #216 | `fix/home-manager-docs` | 2026-06-11 送付 |

#217 は戦略的に最初: マージされると**上流 CI が初めて全単体テストを実行する**ように
なり、以降の回帰テスト付き PR が「CI が緑」を実証できる。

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
14. `fix/template` — 閉済み issue #188 を引用（templates.default が宙ぶらりんの件）
15. `docs/readme` — Quickstart が `nix flake init -t` に言及するため **fix/template が先**
16. `docs/manual` — 表が `emacsclient.enable` の default=false を記載しているため
    **fix/emacsclient-default が先**。さらに**いきなり PR せず draft PR #16 にコメント
    して意向を聞くのが先**（README 自身が「#16 を API に自信がついたら作り直す」と
    書いており、メンテナ本人の作業領域のため）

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

## PR 本文の作法

- 各 PR に「再現ワンライナー（`nix-instantiate --eval --expr ...`）+ 追加したテスト名」を
  入れる。このプロジェクトの規模ならセルフレビューだけでマージ判断できる
- タイトルはリポジトリ慣習の conventional commits（`fix: ...` / `fix(ci): ...`）
- 関連 issue / 原因コミットを必ず参照する（上の各項目に記載）
