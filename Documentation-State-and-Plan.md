# Documentation State and Plan

本体ドキュメント（README / texinfo マニュアル）の現状監査と改善プラン。2026-06-10 時点。

> **進捗 (2026-06-10): プラン1〜3 を develop で実施済み。**
> `docs/readme`（README 修正＋Key features＋Quickstart）、`docs/manual`
> （`doc/emacs-twist.org` を死んだ枝からサルベージ＆現行化、5行→673行）を
> develop に merge。`doc/emacs-twist.info` も再生成（36→1254行）。topic 枝は
> origin に push 済み（PR は方針確定後）。`.info` 再生成の罠は [[Build Notes and Gotchas]] 参照。
>
> **注意 (2026-06-11)**: upstream に DRAFT PR #16 "docs(manual) initial draft" が存在し、
> 自フォークの `docs/manual` ブランチと内容が重複する可能性がある。PR 送付前に
> upstream PR #16 の状態を確認し調整すること（→ [[Fork and Branch Model]]）。

## 一番大事な発見：ドキュメントは「無い」のではなく「死んだ枝に埋もれている」

`upstream/doc` ブランチに、**質の良いマニュアル草稿が既に存在する**。が——

- 最終コミット **2023-01-06**（3年半放置）。master は doc 枝から **358 コミット先行**、
  doc 枝は **18 コミット**先行（全部2023年の WIP）。**そのままマージは不可能**。
- README L11 の「There is a branch. I will rework on it after I gain more confidence
  with the API」が指すのがこの枝。その rework は来なかった＝**ドキュメント作業は2023年に停止**。
- 旧 API（`inventories`、旧 template 構造）で書かれ、旧 refactor と混在している。

`doc/emacs-twist.org`（doc 枝）の Introduction が網羅している良い内容:

- **Lock individual packages** — 個別パッケージの version lock、`emacsWithPackages` との違い
- **Support various package repositories** — ソースビルド、Core ELPA を Emacs 特定 rev から
- **Pure vs. impure builds** の区別
- サブプロファイルを最小追加時間で、nix eval-friendly API、exec-path への給餌、ほぼゼロランタイム

→ 方針は**「新規に書く」ではなく「この文章をサルベージして現行 API に更新する」**。
メンテナはドキュメントを放棄しており、競合の心配は無い（むしろ場は空いている）。

## README の具体的な問題（master）

**事実誤り・タイプミス**
- L32 `betweeen`（e が3つ）
- L33 `the wrapper fetches pre-built package archives **from for** most ELPA...`（"from for"）
- L27 表の `​+nomake+​ rice` セル … org 取り消し線マークアップが壊れて変な表示

**古い・誤解を招く**
- L7「completely lacks proper documentation」＋ L11 が死んだ doc 枝(#16)へ誘導
- L14「package development (with nomake)」← L9 では「nomake は rice に置換中」と矛盾
- L9/L50 のリンク（akirak/nix-config, emacs-twist/examples）が古い可能性（要確認）

**フレーミング/構造の欠落（最重要）**
- source build + 個別 version lock は L32/L39 に**一応**書いてあるが散文に埋もれて主役でない。
  doc 枝は "Lock individual packages" として見出し化している。これを README でも前面に。
- **Quickstart / 使い方が皆無**。flake input、`makeEnv` の最小例、template への導線が無い。
  README として最大の欠落。

## ターゲットのドキュメント構成

| 媒体 | 役割 |
|---|---|
| `README.org` | 短い orientation：何で・誰向けで・他との違い（source build + 個別 lock を前面）＋ Quickstart ＋ マニュアルへの導線 |
| `doc/emacs-twist.org` → `.info` | フルマニュアル（doc 枝からサルベージ＆現行化）。Introduction / 要件 / 設定 / API / Troubleshooting |
| examples リポジトリ / template | 実例。template は本体に同梱（→ [[Repository Quality Assessment]] の fix/template と整合させる） |

## 段階プラン（master から topic 枝 → develop へ merge、PR は方針確定後）

1. **`docs/readme`** … README の小さく安全な修正：タイプミス、壊れマークアップ、死んだ枝への誘導除去、
   nomake/rice の整合、**source-build + version-lock を前面化**、**Quickstart 追加**。
2. **`docs/manual`** … `git show upstream/doc:doc/emacs-twist.org` で文章を取り出し、
   現行 API（`registries`、現 template、現 makeEnv オプション）に更新して `doc/emacs-twist.org` を再生。
   `.info` は CI/手元で再生成。
3. 各 topic を develop に merge。本家方針が固まれば `docs/readme` から順に PR（doc は放棄済みなので歓迎される可能性が高い）。

## メモ
- `.texi` は doc 枝で「ユーザーには不要」として削除されている（`fdd6526`）。org → info 生成に寄せる。
- サルベージ時の API 置換チェックリスト：`inventories` → `registries`、template 構造、`makeEnv` 引数名。
