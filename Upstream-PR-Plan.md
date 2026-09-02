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

### 原則の修正：同時に open にする PR は全リポジトリ合計で 3 本まで

メンテナは 1 人なので、「リポジトリごとに 3〜4 本」ではなく **akirak に対する open PR の合計を 3 本以下**に保つ。
返答が来たかどうかではなく、merge・close・変更要求のいずれかでそのウェーブが片付くまで次を足さない。

### Wave A（再開ウェーブ）

1. `overrides/fix/lsp-bridge-replace-vars` — 現行 nixpkgs では `substituteAll` alias が明示的に throw する。実害が最も明確。
2. `twist.nix/fix/parse-setup-non-list-forms` — `isList` → 空リスト → `head` の順の guard で、回帰テストも直接的。最も通りやすい。
3. `twist.nix/fix/emacsclient-default` — `default` 未設定でモジュールが評価エラーになる。
   `false` が正解で、`true` にすると未設定の利用者の PATH に実行ファイルが増える挙動変更になる（Home Manager の `mkEnableOption` も default false）。

### Wave B

4. `twist.nix/fix/tonix-attr-name-regex`
5. `twist.nix` の `templates` 出力削除 — 相談ウェーブに置く必要はない。`1db931c` の削除漏れを完了させるだけの修正として早めに出す。
6. `twist.nix/fix/parse-use-package-edge-cases` — 枠付けを縮小したうえで（後述）。

### Wave C — 回帰テストを足してから出す

7. `fix/gitmodules-single-char-name`
8. `fix/elpa-test-file-filter`
9. `fix/find-from-pinned-error` — 欠損パッケージと期待するエラー文字列を直接 assert する。
10. `fix/write-lock-touch-only-emitted-files` — `update` 直後に `flake.nix` が生成されていないことを見る統合テストが要る。
    `${src}/*.*` は後続の `install ${src}/*.*` と一致しており実装として誤りではないが、#217 の経緯に合わせて `find -print0` にすると受理されやすい。
11. `fix/parse-headers-continuation` — 枠付けを正す（後述）。

### Wave D — home-manager と lock

12. `fix/home-manager-desktop-item-toggle` — バグ修正ではなく**後方互換な機能追加**として説明する。
    `fix/emacsclient-default` の後に rebase し、`false` のとき desktop entry が生成されないことをテストする。
13. `fix/lock-optional-version` — `packageMetadata` 側だけに縮小する（後述）。

### 順序制約

- org-babel の `fix/escape-language-names` / `fix/unescape-commas` / `fix/tangle-arg-untagged-blocks` は 3 本とも `nix/tangleOrgBabel.nix` と `test/test.nix` を触り、**総当たりで相互に競合する**（`git merge-tree` で確認）。同時に open にせず、1 本 merge されるたびに次を rebase する。
- twist.nix の `fix/emacsclient-default` と `fix/home-manager-desktop-item-toggle` は同じファイルを触るが、現状の topic ブランチ同士では競合しない（確認済み）。ただし後に出す方は rebase が要る。

## 回帰テストが無いブランチ

「再現ワンライナー + 追加したテスト名を PR 本文に書く」という自分で決めた作法を、現時点で満たしていないブランチがある。
送付前にテストを足す。

| リポジトリ | テスト無し | テスト有り |
|---|---|---|
| twist.nix | `fix/gitmodules-single-char-name`, `fix/elpa-test-file-filter`, `fix/find-from-pinned-error`, `fix/write-lock-touch-only-emitted-files`, `fix/lock-optional-version`, `fix/emacsclient-default`, `fix/home-manager-desktop-item-toggle` | `fix/parse-headers-continuation`, `fix/parse-use-package-edge-cases`, `fix/parse-setup-non-list-forms`, `fix/tonix-attr-name-regex` |
| elisp-helpers | `fix/gitlab-subgroup-repo`, `fix/hg-url-prefix-regex` | `fix/parse-cask-no-development`, `fix/expand-files-empty-spec`, `fix/parse-pkg-unquoted-requires` |
| org-babel | — | 4 本とも `test/test.nix` を更新済み |
| overrides | 4 本とも無し | — |

overrides にはテストスイート自体が無い（`elisp/` と `flake.nix` のみ）。
ここはテストではなく、評価エラーの再現やビルド結果を PR 本文の証拠にする。

`modules/home-manager.nix` の 2 本も単体テストの対象外なので、`test/home.nix` と `test/justfile` の統合テスト側で示す。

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

## Codex による第二意見（2026-09-02）と検証結果

Codex（GPT-5 系、`--write` でコマンド実行のみ許可）に計画と全ブランチの実差分をレビューさせ、指摘を個別に検証した。
Codex 側は sandbox から Nix daemon に接続できず単体テストスイートを実行できていない（こちらでは実行して全件通っている）。

### 受け入れた指摘

- **同時 open PR の上限はリポジトリ単位ではなく合計**。メンテナは 1 人なので合計 3 本に絞る。
- **回帰テストの欠落**（→「回帰テストが無いブランチ」）。自分で決めた作法を満たしていないブランチが 13 本ある。
- **`fix/lock-optional-version` は広すぎる**。`archiveLockData` 側の hunk は「Version ヘッダ欠落」の経路では到達しない。
  `pkgs/emacs/data/inventory/archive.nix` の `toLockEntry` が `version = versionString (elemAt value 0);` を無条件に設定しており、archive inventory 由来のエントリは必ず version を持つ（確認済み）。
  `persistMetadata = true` で落ちる `packageMetadata` 側だけに縮小し、#160 と #201 の引用も外す。
- **`fix/parse-use-package-edge-cases` の枠付けを一般化しない**（下記の検証結果を参照）。
- **org-babel `fix/headline-level-bare-star` は意味論が逆**。
  `isHeadline = s: substring 0 1 s == "*"` は裸の `*` や `*bold*` も見出し扱いする一方、修正は `getHeadlineLevel` を広げて裸の `*` を level 1 として受理している。
  Org の `org-outline-regexp` は `\*+ `（後続の空白が必須）なので、直すべきは `isHeadline` を狭める側。現状のまま送らない。
- **org-babel `fix/unescape-commas` は不完全**。本家 `org-unescape-code-in-string` は `,,*` や `,,#+` も一段 unescape するが、現在の正規表現は単一カンマしか扱わない。「本家との整合」を名乗るなら複数カンマまで実装する。
- **elisp-helpers `fix/parse-pkg-unquoted-requires` は保留**。`define-package` の requirements は quoted list が仕様で、unquoted list や vector を黙って受理するのは #204 で示された姿勢と合わない。実在パッケージの再現が出るまで送らない。
- **elisp-helpers `fix/hg-url-prefix-regex` は優先度を下げる**。旧正規表現でも通常の `hg+https://...` にはマッチするため、差が出る入力を示せないと単なる cleanup。
- **elisp-helpers `fix/gitlab-subgroup-repo` は範囲が広い**。GitHub と SourceHut の分岐も変えているのにテストが無い。4 パターンの出力を固定してから出す。
- **overrides `fix/vterm-cmake-flags` はビルド証拠が先**。旧コードでも通るなら「何が直るか」が弱い。
- **`docs/readme` は分割必須**。誤記修正・製品説明・Quickstart を 1 本にまとめている。
- **`templates` 出力の削除は相談ウェーブに置かない**。削除漏れの完了として早く出す。
- **`docs/manual` は「聞いて待つ」だけにしない**（→「方針変更が必要なもの」に反映）。
- **org-babel の 3 本は相互に競合する**（`git merge-tree` で総当たり確認）。同時に open にしない。

### 採らなかった指摘

- 「`(use-package)` は修正後も `elemAt form 1` で落ちる」は**そのままでは誤り**。
  実際に評価して確かめたところ、`parseUsePackages {} "(use-package)"` は `{"elispPackagePins":{},"elispPackages":[],"systemPackages":[]}` を返して落ちない（`:ensure` が無いので ename を取る前に除外される）。
  落ちるのは `alwaysEnsure = true` のときだけで、そこでは確かに `error: 'builtins.elemAt' called with index 1 on a list of size 1` になる。
  また `(use-package :ensure t)` は落ちない代わりに ename が `":ensure"` という無意味な値になる。
  **結論としては Codex の主張（一般化するな）が正しい**ので、PR 本文には修正した 2 件だけを書き、「解釈できない形で評価エラーにならない」とは書かない。残る 2 つの穴は別 issue か別 PR として扱う。
- 「`fix/emacsclient-default` と `fix/home-manager-desktop-item-toggle` は現状の topic ブランチ同士で競合する」は誤り。`git merge-tree` で競合しないことを確認した。ただし同じファイルを触るので、後に出す方は rebase が要る。

### 記述の訂正

- `fix/parse-headers-continuation` の説明は「非コメント行で停止」ではなく「**本文を持たないコメント行でも停止**」が正確（`match ";+[[:space:]]*([^[:space:];].*)"` は内容のあるコメント行のみ真）。
  #204 は類例として引用するに留め、#204 を close するとは書かない。
- `docs/manual` ブランチは `doc/emacs-twist.org` だけを変更しており、生成物（info/texi）は含んでいない。計画の記述が間違っていた。
- `fix/template` を「動く template」と呼べる再検証は、この見直しでは行っていない。
- `#209` を `fix/parse-use-package-edge-cases` の根拠として引くのはやめる。直接の証拠ではなく焦点がぼける（`#6`／`#61` も同様に、背景説明としてのみ使う）。

## elisp-helpers

上流 master は `6ed8c56`（2026-06-22）で、以降は dependabot の bump のみ。
5 本とも master にそのまま当たる。

1. `fix/parse-cask-no-development` — development セクション無しは実世界で最頻の形式。最小規模で議論の余地なし。
2. `fix/expand-files-empty-spec` — 空 spec を default として扱う修正。elisp-helpers #37 は背景としてのみ触れる。
3. `fix/hg-url-prefix-regex` — **保留**。旧正規表現でも通常の `hg+https://...` は通るため、差が出る実入力を示せるまで出さない。
4. `fix/parse-pkg-unquoted-requires` — **保留**。非準拠の `define-package` を黙って受理する変更で、実在パッケージの再現が要る。
5. `fix/gitlab-subgroup-repo` — 挙動変更を含むため最後。GitHub と SourceHut の分岐も変わっているので、4 パターンの出力を固定するテストを先に足す。

旧計画の 6 番目（twist.nix #225 の `:url` シンボル参照）は **削除**。
上流 `8db7378` が twist.nix 側で解決済みで、elisp-helpers の `flakeRefAttrsFromElpaAttrs` には手が入っていない。

## org-babel

上流 master は `e39a14e`（2026-06-12、当方の #9 マージが最新）で、以降変化なし。
4 本とも master にそのまま当たる。

1. `fix/headline-level-bare-star` — **送らない**。`getHeadlineLevel` を広げるのではなく `isHeadline` を狭めるのが筋（Codex 指摘、上記参照）。
2. `fix/escape-language-names`
3. `fix/unescape-commas` — **要修正**。`,,*` と `,,#+` を扱えるようにしてから「本家との整合」を名乗る。
4. `fix/tangle-arg-untagged-blocks` — **挙動変更**なので最後。
   issue #6（tangleArg のリスト化）は実装していないので、布石として持ち出さずこの不具合だけを説明する。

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
4. `fix/vterm-cmake-flags` — **ビルド証拠が先**。`cmake .. $cmakeFlags` への修正は `$cmakeFlags` を実際に渡す挙動変更を含む。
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
