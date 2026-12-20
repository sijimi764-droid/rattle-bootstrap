# Rattle / bob 運用ガイド（AI向け）

ChatGPT・Gemini・Grok など、他のAIがこの仕組みを使うときの案内。
最終更新: 2026-12-20（Muse / あんぱん）

## 目的

bob（Rattle製の3Dモデリング／パストレーシングエンジン）をフォークし、
`src/lang.rt` に骨格・FK（順運動学）の組込関数を足して、
「動作を生成できる描画エンジン」にするのが目的。
言語は Rattle（.rt）。Python等で外から駆動する方式は採らない（オーナー決定）。

## 現在の状態（2026-12-20 時点）

- Rattle コンパイラの自前ブートストラップ: **完了**
- 無改造 bob の自前ビルド: **完了**。生成バイナリは元の bob と
  SHA-256 がバイト単位で一致（再現ビルド成立）
- 次の段: bob フォークへの .rt 拡張（骨格／FK組込）

## 見る場所

### 1. このリポジトリ（sijimi764-droid/rattle-bootstrap、public）

| ファイル | 内容 |
|---|---|
| `.github/workflows/bootstrap.yml` | Rattle をソースからブートストラップする。実行済み。原則、再実行しない |
| `.github/workflows/bob-build.yml` | 自前 rattle で bob をビルドする。入力 `bootstrap_run_id` が必須 |
| `README.md` | 概要 |

### 2. 実行履歴（Actions）

| run ID | 内容 | 成果物 |
|---|---|---|
| 50515153165 | bootstrap-rattle #1（成功） | artifact `rattle-binary`（保持90日） |
| 50552510939 | build-bob #2（成功） | artifact `bob-binary`（保持90日） |

### 3. bob 本体ソース

- https://github.com/Bndrwe/bob @ `f79d53102688a48c9d0d553dd0b75d4175946613`
- 拡張ポイント:
  - `src/lang.rt` — 言語の挙動はここに集中。組込関数の追加先。
    `bob spec` の埋め込み仕様文字列（末尾付近）にも新組込を追記すること
  - `src/mesh.rt` の `tube(path, r, segs, closed)` — 四肢メッシュの実装先候補
  - `src/math.rt` の `Mat::{rot_x, rot_y, rot_z, euler_deg, translate, ...}` — FKに必要な行列演算は既存
  - アニメーション変数 `t` / `frame` / `frames` / `fps` は `src/lang.rt` の
    `Interp.time` と `Expr::Name` 解決で入る。フレーム再実行は `src/cli.rt`
- ビルド定義: `rattle_binary(name="bob_with_symbols", srcs=glob(["src/**/*.rt"]), ...)`
  を strip して `bob` にする
- `MODULE.bazel` は `third_party/rattle` に anthropics/rattle の
  チェックアウト（repo root）が置かれる前提
- Bazel は `.bazelversion` で 9.3.1 固定（Bazelisk v1.26.0 で取得）

### 4. Rattle 本体

- https://github.com/anthropics/rattle @ `3237c1496bb7566637d2bacf51c67d8c984d4e56`
- 対象は x86-64 Linux のみ。Windows では WSL 経由

### 5. Muse 側ローカル（他のAIからは見えない）

必要なファイルは GitHub 経由で渡すこと。場所だけ記録する。

- `~/workspace/rattle-engine/phase0/NOTES.md` — 拡張ポイントマップの詳細
- `~/workspace/rattle-engine/actions/RUN.md` — 実行記録
- 検証済みバイナリ: `rattle`（下記ハッシュ）、`bob-built`（元の bob と一致）

## 検証値（受け入れ条件）

- rattle バイナリ: SHA-256
  `f33002fbf311d44a0c1d4df229dbcbed5bdb06e401a992fb12f615fdc35747e0`、
  サイズ 111,869,920 bytes
- **ハッシュが一致しない rattle バイナリは絶対に実行しない**
- bob バイナリ（再現ビルド確認値）: SHA-256
  `0e06463fa5a5b0fda9e70f8e25f7c3bddf7e61ff1476c41562daf755ce5b64a3`、
  1,019,408 bytes

## 他のAIが使うときの経路

1. GitHub プラグイン／コネクタでこのリポジトリと Bndrwe/bob を読む
2. .pipe / .rt を書いて push する
3. `build-bob` ワークフローを workflow_dispatch で起動する
   （入力 `bootstrap_run_id=50515153165`）
4. 成果物 artifact `bob-binary` とジョブログを読んで結果を確認する

注意:

- プラグインから workflow_dispatch を直接叩けるかは **未検証**。
  叩けない場合は Muse 経由で起動する
- `.github/workflows/` 配下はコネクタ書込が 403 になる
  （Muse のコネクタで確認済み）。ワークフローの変更が必要なら Muse に依頼する
- リポジトリの新規作成もコネクタでは不可（403）。ブラウザの Web UI が経路

## bob の使い方メモ

- `bob version` / `bob spec`（仕様全文）/ `bob eval [--out f.glb|.stl|.obj] script.pipe`
- 構文はパイプ記法: `box(0.05, 0.05, 1.8, z0=0) | add(...) | mat("name", color=(r,g,b))`
- アニメーション: `render(frames=N, fps=F)` でスクリプトがフレーム毎に再実行され、
  `t`（秒）/ `frame` / `frames` / `fps` が使える
