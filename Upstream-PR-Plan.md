# Upstream PR Plan

2026-06 バグ修正サイクル（→ [[Bugfix Cycle 2026-06]]）の成果を本家に送る計画。
ワンメンテナ（akirak）のリポジトリなので、**一度に 3〜4 件まで、返答を見てから次のウェーブ**を原則とする。
修正内容・再現コマンドの材料は [[Bugfix Cycle 2026-06]] 参照。

**最終見直し: 2026-09-02**（前回の更新は 2026-07-13）。
見直し時点の上流 master は `35b0bbe`（2026-08-17）。

## 2026-09-02 見直しの結論

- twist.nix #223（`lib.emacsBuiltinLibraries` の削除）は 2026-07-02 にマージ済みで、「削除同意済み・PR 待ち」の項目は消滅した。
- twist.nix #225 は akirak 自身が #226 で修正し、2026-07-14 に close された。
  修正は elisp-helpers ではなく twist.nix の `pkgs/emacs/data/inventory/elpa.nix` に入ったので、elisp-helpers のバックログからこの項目を外す。
- 未送付ブランチが直そうとしているバグは、twist.nix・elisp-helpers・org-babel・overrides のいずれも上流 master に残っている。
- 上流の再フォーマットで twist.nix の 2 本が master に当たらなくなったが、`local` 側に解決済みのコミットがあるので、そこから切り直せば済む。
- `fix/template` と `docs/manual` は、メンテナが過去に明示した方針と正面から衝突するので、**PR の形を変える**（後述）。
- 計画に載っていなかった `fix/tonix-attr-name-regex` を Wave 3 に追加する。
- 上流の open issue 11 件と discussion 5 件を通しで見て、各 PR から引用できるものを整理した（→「上流 issue / discussion の棚卸し」）。
- akirak 自身がバグと認めたまま 2 年半 open の #149（`:renames`）を新規候補に加えた。

見直しの検証方法は以下のとおり。

- 各ブランチについて `git merge-tree --write-tree master <branch>` で master への適用可否を確認した。
- 適用できるブランチについては、変更対象の行が master に残っていることを `git show master:<file>` で個別に確認した（＝バグが未修正であることの確認）。
- 上流 issue は open 全件を読み、各ブランチの主題で closed も検索した。
- `local`（master `35b0bbe` にリベース済み）で単体テストが全て通ることを確認した。
  `bash -O globstar -O nullglob -o pipefail -c 'nix-instantiate --strict --eval --json pkgs/build-support/**/test*.nix | jq'` が 5 ファイルとも `[]` を返す。

## 送付済み・マージ済み

| PR | ブランチ | 状態 |
|---|---|---|
| twist.nix #216 | `fix/home-manager-docs` | ✅ 2026-06-11 マージ済み |
| twist.nix #217 | `fix/ci-unit-test-glob` | ✅ 2026-06-11 マージ済み（形変更あり） |
| twist.nix #218 | `fix/comp-native-pre-emacs30` | ✅ 2026-06-14 マージ済み |
| twist.nix #221 | `fix/write-lock-git-check` | ✅ 2026-07-01 マージ済み |
| twist.nix #222 | `fix/lock-version-error-message` | ✅ 2026-07-01 マージ済み |
| twist.nix #223 | `fix/remove-emacs-builtin-libraries` | ✅ 2026-07-02 マージ済み（issue #220 を close） |
| org-babel #9 | `fix/params-empty-quoted-value` | ✅ 2026-06-11 マージ済み |

#223 により、手元の `fix/emacs-builtin-libraries`（削除された引数を復元する旧案）は完全に不要になった。
このブランチは削除してよい。

**#221 / #220 の顛末**: #220 は「壊れたまま誰も呼んでいない experimental API は直すより消す」と issue で提案し、akirak が削除に同意して #223 で決着した。
#221 は同じ「未使用 API では」の疑いがありながら、akirak が意図的に追加した公開 API（`cde4ce6`）で `doc` にも記載があるため、削除は主張せず 2 行の正しさ修正として送り、`generateLockDir` の維持意向を本文で質問した。
akirak は「設定リポジトリごとに複数の lock ディレクトリを扱う場面がある」として **`generateLockDir` を維持**すると回答し、修正をそのままマージした。

**記録の訂正**: 当時「`generateLockDir` は `makeApps` に配線されておらず、CI/justfile は `.#lock` / `.#update` を使う」と書いたが、これは誤りだった。
`.github/workflows/smoke-test.yml:59` が `nix develop -c just local-lock-2` を実行し、この recipe（`test/justfile`）が `nix run .#emacs.generateLockDir` を 3 回呼ぶ。
`local-lock-2` は 2023-11 の `ccb2408` から存在する。
つまり `write-lock-2.bash` 側の経路は CI で実際に踏まれており、akirak が維持を選んだのは自然な判断だった。
`just test` のターゲット依存には含まれないので、手元の `just test` だけでは踏まない点に注意。

**#217 の形変更について**: 送付時は `shopt -s globstar nullglob` で実装していたが、メンテナが `find -print0 | while IFS= read -r -d ''` スタイルに差し替えてマージした。
今後の shell スクリプト系 PR は `find` スタイルに揃える方が通りやすい。

## 上流の変化（2026-07-13 → 2026-09-02）

| 日付 | コミット / PR | 内容 | 手元への影響 |
|---|---|---|---|
| 2026-07-14 | `a4dd74c` | `pkgs/emacs/data/inventory/elpa.nix` を nixfmt-rfc-style で再整形 | `fix/elpa-test-file-filter` が競合 |
| 2026-07-14 | `8db7378` (#226) | `elpa-packages` のシンボル参照 `:url` を解決（issue #225 を close） | 同ファイル。elisp-helpers 側の課題ではなくなった |
| 2026-07-14 | `5842f39` | deadnix 準拠 | 今後の PR も deadnix を通す必要がある |
| 2026-07-19 | `a09347c` (#232) | `makeApps` が作る app に description を設定 | 競合なし |
| 2026-08-02 | `6d770ec` (#235) | `pkgs/emacs/lock/flake-lock.nix`（死にコード）を削除、issue #234 を close | `generateLockDir` 自体は維持。lock 系ブランチに影響なし |
| 2026-08-16 | `dd54307` (#236) | `modules/home-manager.nix` を再整形 | `fix/home-manager-desktop-item-toggle` が競合 |
| 2026-08-16 | `14ff510` (#236) | `stdenv.isDarwin` → `stdenv.hostPlatform.isDarwin` | home-manager 系ブランチは新しい書き方に合わせる |

これ以外は dependabot の bump のみ。
master への push は 2026-08-17 の `35b0bbe` が最後で、それ以降は静かな状態。

新しい外部報告者（ren-lingyu）が 2026-07-13〜14 に #225 / #228 / #230 を立てている。
#225 は上記のとおり修正済み。
#228（`buildInfo` が include される texi を独立マニュアル扱いする）と #230（`type = "melpa"` が symlink の recipe を除外する）は、akirak が設計上の理由で難色を示しており、こちらから追わない。
#227（flake の subdirectory 参照の回避）は akirak 自身の課題。

## 上流 issue / discussion の棚卸し（2026-09-02）

open issue 11 件と discussion 5 件を通しで確認し、各ブランチから引用できるもの・追わないものを整理した。

### PR 本文から引用するもの

| 引用先 | 状態 | 使うブランチ | 使い方 |
|---|---|---|---|
| #204 | CLOSED (2025-09-08) | `fix/parse-headers-continuation` | 非準拠ヘッダで評価が落ちた実報告。「サポートしろではなくクラッシュをやめるだけ」 |
| #209 | OPEN (2026-01-21) | `fix/parse-use-package-edge-cases` | akirak が「elisp は評価せず静的走査のみ」と明言。**close はしない**（条件分岐対応の要望であり、こちらの修正は別物） |
| #188 | CLOSED (2025-03-02) | template 参照の削除 | template が壊れているという報告。修正せず close された経緯 |
| #206 | OPEN (2025-11-15) | `docs/readme` | 新規利用者のドキュメント不満。ただし akirak の返答（2026-05-28）は「AI 製コメント」への皮肉で温度は低いので、前面に出さず補強程度に使う |
| #160 | OPEN (2024-05-28) | `fix/lock-optional-version` | GNU ELPA の旧アーカイブ消滅と `archive.lock` の脆さ。#201 の背景でもある |
| elisp-helpers #37 | OPEN (2022-12-10) | `fix/expand-files-empty-spec` | package-build の files spec に追随する必要があるという akirak 自身の課題。こちらの修正はその方向に沿う |
| org-babel #6 | OPEN (2024-08-08) | `fix/tangle-arg-untagged-blocks` | `tangleArg` のリスト化要望。`elem` で自然に拡張できる布石になる |
| overrides の背景 #61 | OPEN (2022-11-15) | overrides の 4 本 | akirak は overrides リポジトリを「共有可能な override 置き場」にする意図で、テストスイート整備後に close する意向。壊れた override の修正はその路線に沿う |

`fix/emacsclient-default` と `fix/home-manager-desktop-item-toggle` に対応する issue は存在しない。
引用に頼らず、実害（前者は `default` 未設定で評価エラー、後者はランチャー重複）を本文で説明する。

### 追わないもの

- #227（flake の subdirectory 参照）は akirak 自身の課題。
- #228（texi の include をマニュアル扱い）と #230（melpa registry が symlink を除外）は、akirak が設計上の理由で難色を示している。
- #186（recipe 更新の検知）、#152（mu4e など外部成果物依存）、#65（build 関数の公開）は設計課題で、バグ修正のウェーブとは別軸。
- #112 / #135 は当時の設定・CI の問題で close 済み。こちらのブランチとは無関係。

### メンテナの反応速度について

こちらの小さな修正 PR（#216〜#223）は当日〜翌日にマージされている。
一方 PR #192（darwin の Emacs.app 出力、cmacrae, 2025-06-19）は 1 年以上 open のままで、discussion #193 で利用者が同じ問題に当たっている。
PR #16（マニュアル draft）も 2022 年から放置されている。
つまり**小さく明らかに正しい修正は通るが、モジュールの設計に踏み込む変更は滞留する**。
`fix/home-manager-desktop-item-toggle` は既存の挙動を default で維持する最小の追加に留める。

## ブランチ現況（twist.nix）

`master` = `35b0bbe` に対する状態。

| ブランチ | master への適用 | 対象バグ | 備考 |
|---|---|---|---|
| `fix/parse-headers-continuation` | ✅ | 残存 | |
| `fix/parse-use-package-edge-cases` | ✅ | 残存 | |
| `fix/parse-setup-non-list-forms` | ✅ | 残存 | |
| `fix/gitmodules-single-char-name` | ✅ | 残存 | |
| `fix/tonix-attr-name-regex` | ✅ | 残存 | 旧計画に載っていなかった |
| `fix/elpa-test-file-filter` | ❌ 競合 | 残存 | `local` の `ac5a14a`（解決済み・nixfmt 準拠）から切り直す |
| `fix/find-from-pinned-error` | ✅ | 残存 | |
| `fix/write-lock-touch-only-emitted-files` | ✅ | 残存 | |
| `fix/lock-optional-version` | ✅ | 残存 | |
| `fix/emacsclient-default` | ✅ | 残存 | |
| `fix/home-manager-desktop-item-toggle` | ❌ 競合 | 残存 | `local` の `7bad99e`（解決済み・`hostPlatform` 対応）から切り直す |
| `fix/template` | ✅ | — | 方針変更（後述） |
| `docs/readme` | ✅ | — | template の扱いに依存（後述） |
| `docs/manual` | ✅ | — | 方針変更（後述） |
| `fix/emacs-builtin-libraries` | — | 解決済み | #223 で不要。削除してよい |

競合 2 本は、`local` が master `35b0bbe` にリベース済みで該当コミットがそのまま master に載る形になっているため、`git checkout -b <topic> master && git cherry-pick <sha>` で切り直せる。

## 送付計画

### Wave 3a — パーサ堅牢化（回帰テスト付き）

1. `fix/parse-headers-continuation` — **#204 を必ず引用**。
   「非準拠ヘッダをサポートしろではなく、クラッシュをやめるだけ」という枠付けがメンテナの close 判断と整合する。
2. `fix/parse-use-package-edge-cases` — **#209 を引用できる**。
   akirak は #209 で「twist.nix は elisp を評価せず `use-package` 宣言を静的に走査するだけ」と明言している。
   よって「解釈できない形を解釈しろ」ではなく「静的走査が解釈できない形で評価エラーにならない」という枠付けにする（#204 と同じ形）。
3. `fix/parse-setup-non-list-forms`

### Wave 3b — パーサ堅牢化の残り

4. `fix/gitmodules-single-char-name`
5. `fix/tonix-attr-name-regex` — 1 文字の attr 名が不要にクォートされる正規表現の修正。
   詳細は [[Nix Regex and String Gotchas]] と [[Bugfix Cycle 2026-06]]。
6. `fix/elpa-test-file-filter` — 切り直しが必要。
   #226 で同じファイルに手が入っているので、リベース後の形で再度単体テストを通してから送る。

### Wave 4 — lock 層（やや説明が必要）

7. `fix/find-from-pinned-error`
8. `fix/write-lock-touch-only-emitted-files` — `write-lock-1.nix` は `.#lock` / `.#update` が通る実運用パスなので、#221 と違い「コールドパス」ではない。
9. `fix/lock-optional-version` — **PR #201（archive 廃止 draft）との干渉を本文で明示**。
   「#201 が先に入るなら `archiveLockData` 側の hunk は落とす」と書いておく。
   ただし #201 は 2025-09-25 を最後に 1 年近く動いておらず、優先度は低いと見てよい。
   `archive.lock` の脆さ自体は #160 に背景があるので、本文で触れると位置づけが伝わる。

### Wave 5 — home-manager モジュール

この 2 本に対応する upstream issue はない。
モジュールの設計に踏み込む PR は滞留しがち（#192 が 1 年以上 open）なので、実害の説明を短く、diff を最小に保つ。

10. `fix/emacsclient-default` — `emacsclient.enable` は `default` がないため、設定しない利用者は評価エラーになる。
    リポジトリ側の `test/home.nix:23` が `emacsclient.enable = true;` を明示しているため CI では露見しない、という点を本文に書く。
11. `fix/home-manager-desktop-item-toggle` — 切り直しが必要。
    非 Darwin で desktop item が無条件にインストールされ、自前で `xdg.desktopEntries` を持つ利用者はランチャーに 2 つ表示されるが、モジュール側を抑止できない。
    `programs.emacs-twist.desktopItem.enable`（default true で現状維持）を追加する。
    emacs-config で `desktopItem.enable = false` を実利用して検証済み。

### Wave 6 — 要相談（PR の前に意向確認）

12. flake の `templates` 参照（`fix/template` の代替）— 後述。
13. `docs/readme` — 後述。
14. `docs/manual` — 後述。

## 方針変更が必要なもの

### template（`fix/template` → 「宙ぶらりんの参照を消す」PR）

`1db931c`（2025-03-05, "chore: Drop the flake template"）で akirak は template ディレクトリを意図的に削除している。
コミットメッセージは「outdated かつ unmaintained。ちゃんとしたドキュメントサイトができるまでは動く実例を参照してもらう方がよい。template は役に立たないのでいったん消す」。
issue #188（template が壊れている報告）も、修正ではなく「terlar/emacs-config を見てほしい」という返答で 2025-03-03 に close されている。

一方で `flake.nix:17-22` の `templates.default = { path = ./template; }` は残っており、master には `template/` が存在しない。
つまり上流に残っているのは「削除し損ねた宙ぶらりんの参照」で、これは #220 → #223 と同じ形（壊れた参照は直すより消す）で片付けられる。

- **推奨**: `flake.nix` から `templates` 出力を削除する最小 PR を出し、本文で `1db931c` と #188 を引用する。
- 手元の `fix/template`（動く template の復元）は、PR にはせず「必要なら出せる」とだけ添える。
  復元を先に投げると、メンテナが明示的に下した判断を覆す提案になり、通らない可能性が高い。

### docs/readme

現状の `docs/readme` は Quickstart で `nix flake init -t github:emacs-twist/twist.nix` を案内しており、template の存在が前提になっている。
上記のとおり template は復活させない方針にするので、**Quickstart から template の節を落とし、Configuration Examples への誘導に置き換える**必要がある。
それ以外（誤りの修正・主要機能の可視化）は master の README（2026-01-01 の `418850d` 以降変化なし）に対してそのまま有効。
#206（新規利用者からのドキュメント不満）を補強に使えるが、akirak の返答は温度が低いので前面には出さない。

### docs/manual

akirak は draft PR #16 で 2024-01-04 に次のように述べている。

- 「Nix プロジェクトでドキュメントをソースと同居させるのは好まない。ドキュメント更新のたびに利用者が flake input を更新しなければならないのは望ましくない」。
- 「別リポジトリのユーザドキュメント（Hyprland Wiki のような形）を作り、ソースリポジトリには ADR だけ置く」のが構想。

したがって **`doc/emacs-twist.org` と生成物を twist.nix 本体に入れる PR は方針と衝突する**ので、そのままでは送らない。

- **推奨**: PR #16 か Discussions で「別リポジトリのドキュメントを立てるなら、サルベージ済みの org 原稿を初期投入に使えるが、どうか」と聞く。
- 返答が得られるまで `docs/manual` はフォーク内に保持する（[[Documentation State and Plan]] 参照）。
- 本体には 2025-08-19 の `f23fc45` で deepwiki バッジが入っており、メンテナが外部ドキュメント寄りである裏付けになる。

## elisp-helpers

上流 master は `6ed8c56`（2026-06-22）で、以降は dependabot の bump のみ。
5 本とも master にそのまま当たる。

1. `fix/parse-cask-no-development` — development セクション無しは実世界で最頻の形式。最小規模で議論の余地なし。
2. `fix/expand-files-empty-spec` — elisp-helpers #37（package-build の files spec に追随する必要がある、という akirak 自身の課題）を引用できる。
3. `fix/hg-url-prefix-regex`
4. `fix/parse-pkg-unquoted-requires`
5. `fix/gitlab-subgroup-repo` — 挙動変更を含むため最後。

旧計画の 6 番目（twist.nix #225 の `:url` シンボル参照）は **削除**。
上流 `8db7378` が twist.nix 側で解決済みで、elisp-helpers の `flakeRefAttrsFromElpaAttrs` には手が入っていない。

## org-babel

上流 master は `e39a14e`（2026-06-12、当方の #9 マージが最新）で、以降変化なし。
4 本とも master にそのまま当たる。

1. `fix/headline-level-bare-star`
2. `fix/escape-language-names`
3. `fix/unescape-commas` — 「本家 org-babel-tangle との整合」という枠付けで。
4. `fix/tangle-arg-untagged-blocks` — **挙動変更**なので最後。
   issue #6（tangleArg のリスト化要望）に `elem` で自然に拡張できる布石である旨を書くと、単なるバグ修正以上の価値が伝わる。

## overrides

twist.nix #61 で akirak は overrides リポジトリを「共有可能な override 置き場」として整備し、テストスイートを入れたら close する意向を示している。
壊れた override を直す PR はその路線にそのまま乗る。
上流 master は `3911769`（2026-05-05）で、以降変化なし。
4 本とも master にそのまま当たり、`pkgs.substituteAll` も `elisp/lsp-bridge.nix:4` に残ったまま。
送付順は実害の大きさと diff の小ささを優先し、挙動変更を含むものを最後とする。

1. `fix/lsp-bridge-replace-vars` — **先行候補**。
   `pkgs.substituteAll` は 2025-05-23 に nixpkgs から削除済みで、lsp-bridge を含む構成は現行 nixpkgs で評価エラーになる。
   実害が明確で diff は最小規模。
2. `fix/overlay-nix-files-only` — `.nix` 以外ファイルのフィルタ追加と、`overrideScope'` → `overrideScope` のコメント更新（上流コミット `d9e5636` との整合）。
3. `fix/jinx-host-platform` — クロスコンパイル時の `targetPlatform` → `hostPlatform` 修正。
   rime.nix との不整合解消という説明が添えやすい。
   twist.nix 本体でも `14ff510` で同種の是正が入っており、時流に合う。
4. `fix/vterm-cmake-flags` — `cmake .. $cmakeFlags` への修正は `$cmakeFlags` を実際に渡す挙動変更を含む。
   これまで偶然ビルドが通っていた経緯（buildInputs の emacs 経由で `emacs-module.h` が見つかっていた）を PR 本文で説明し、最後に送る。

## 新規候補（未検証。報告前に再現が必要）

#226 で入った `elpa-packages` のシンボル参照解決に、コード読みだけの懸念がある。
`pkgs/emacs/data/inventory/elpa.nix` の `externalPackages` は、`filterAutoSync` と `checkUrl` を通した後の attrset を `orig` として参照し、`inherit (orig.${entry.url}) url;` で解決する。

- 参照先エントリが先行フィルタで落ちている場合（`auto-sync-only = true` かつ参照先に `manual-sync` がある、参照先の `url` が `bzr::` など）、missing attribute で評価が落ちる可能性がある。
- 参照が多段（A → B → C）の場合、`orig` は解決前の値なので一段しか解決されない可能性がある。
- `isSymbolicReference = url: match "[-@+a-z0-9]+" url != null;` は大文字や `.` を含むパッケージ名を取りこぼす。

いずれも**未検証**。
報告するなら、合成した `elpa-packages` を食わせて `elpa.nix` を直接評価する最小再現を先に作る。

### issue #149（`:renames` の宛先が空のとき）

#149（2024-01-11, brsvh）は magit-section を GNU ELPA から入れると `mv: missing destination file operand` でビルドが落ちるという報告で、akirak が「`:renames` の扱いのバグだと思う、後で直す」と認めたまま 2 年半 open になっている。
メンテナが自認しているバグなので通りやすい題材だが、**現状の master では原因が特定できていない**。
`pkgs/emacs/build/default.nix` の `renamePhase` は `dest == ""` を `.` に写す処理を持っており、これは `eb22dd9`（2022-01-12）から入っていて報告より古い。
したがって「宛先が空だから引数が足りない」という単純な筋ではない。
着手するなら、まず magit-section の GNU ELPA エントリで再現を取り、`renamePhase` が実際に生成する `mv` 行を確認するところから始める。
再現しないなら、その旨をコメントして close を提案する方が価値がある。

## PR 本文の作法

- 各 PR に「再現ワンライナー（`nix-instantiate --eval --expr ...`）+ 追加したテスト名」を入れる。
  このプロジェクトの規模ならセルフレビューだけでマージ判断できる。
- タイトルはリポジトリ慣習の conventional commits（`fix: ...` / `fix(ci): ...`）。
- 関連 issue / 原因コミットを必ず参照する（上の各項目に記載）。
- 変更対象ファイルが既に nixfmt-rfc-style で整形済みかを確認し、その形に合わせる。
  `modules/home-manager.nix` と `pkgs/emacs/data/inventory/elpa.nix` は整形済み、`pkgs/build-support/` 以下は未整形なので既存の形を保つ。
- `5842f39` 以降 deadnix 準拠が入っているので、未使用の引数や束縛を増やさない。
- home-manager モジュールでは `stdenv.isDarwin` ではなく `stdenv.hostPlatform.isDarwin` を使う。
- shell スクリプトは `find -print0` スタイルに揃える（#217 の顛末）。
- メンテナは #228 / #230 で「設計の外側に広げる要望」に難色を示している。
  スコープを広げず、既存の設計内で明らかに正しい最小修正として出す。
