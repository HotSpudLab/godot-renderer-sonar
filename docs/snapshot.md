# Renderer Sonar 0.2.1 · Godot 4.8

[English quick start](#english-quick-start) · [Captures from 0.2.0](#captures-from-020)

Godotエディタから実行中のゲームで **F2** を押すと、画面と描画設定を同じフォルダに保存します。レンダラーやプロジェクト設定を変えて比較する場合は、各条件で同じ場面を撮影し、画像と設定値を見比べてください。

<a id="020-ja"></a>
## 0.2.0で撮影した記録

`settings.json` の `sonar` が `0.2.0` の場合、次の点に注意してください。

- `viewport.use_hdr_2d` が `true` で `renderer` が `forward_plus` または `mobile` なら、PNGが画面より暗い可能性があります。画像の明暗差だけでレンダラーの違いを判断できません。
- HDR 2Dと背景透過を併用した場合、PNGで透明度が失われることがあります。
- 概要に面光源の行がありません。JSONの `lights.same_world` で `AreaLight3D` を確認してください。内部ノードのライトやカメラのパス・設定、シーンのパスも記録されることがあるので、共有前に確認してください。
- `editor_only` と距離フェードの設定が記録されません。ツリー上で表示状態が同じでも、照明の見え方は変わり得ます。

## 導入

1. 対象の `project.godot` の隣に `addons` がなければ作成します。リポジトリまたは配布ZIPの `addons` 内から `renderer_sonar` フォルダだけをそこにコピーします。隠しファイルを含め、`local/.gdignore` と `local/.gitignore` を残してください。
2. Godotの「プロジェクト設定」→「グローバル」→「自動読み込み」（Autoload）で `res://addons/renderer_sonar/renderer_sonar.gd` を選び、未使用の名前（例 `RendererSonar`）で追加します。`project.godot` に登録が残ります。Pluginsタブでの有効化は不要です。
3. ゲームを実行し、起動時の **SONAR | Ready · F2** を確認します。表示がなければAutoloadの登録と出力ログを確認してください。Readyは起動時の確認結果です。キー競合や撮影時の空き容量は保証しません。
4. ゲームにフォーカスを合わせ、修飾キーを離してF2を押します。SONARの保存通知と出力ログの保存先を確認してください。

F2はゲームにも届きます。ゲームが先に入力を処理すると撮影できない場合があります。競合時はスクリプト冒頭の `CAPTURE_KEY` を、ゲームやエディタで使っていない単独キーに変更し、再起動してください。

保存画像への写り込みを防ぐため、SONARの通知は撮影時に一瞬消え、連続撮影ではちらついて見えることがあります。

## 保存先と記録

既定はOSのピクチャフォルダ内の `Renderer Sonar/<プロジェクト名>/` です。同期対象になっている場合があります。変更する場合だけ、OSのファイル管理画面から `addons/renderer_sonar/local/output.txt` を作り、プロジェクト外にある既存フォルダの絶対パスをUTF-8で1行、引用符なしで記入して再起動します。例は `D:/Captures/MyGame` です。ファイルがない場合と空の場合は既定に戻ります。指定先の入力ミスは自動修正しません。

- **Snapshot saved** で、UTC日時・レンダラー名・連番のフォルダに3ファイルが揃います。
- **Not ready** の場合は、設定と出力ログを確認してゲームを再起動してください。
- **Partial save / Save failed** の場合はログで成否を確認し、書き込み権限や空き容量を確認してください。失敗したファイルが残ることがあります。

`summary.md` は概要、`screenshot.png` はルートViewportの画像、`settings.json` は全観測記録です。フォルダごと移動・改名できます。AIに渡す場合は画像と全記録も含め、画面、プロジェクト名、シーンやノードのパスを共有してよいか確認してください。

## 読み方と制約

描画直前に設定を読み、描画後に画像を取得します。比較する前に、`summary.md` の冒頭と `settings.json` の次の項目を確認してください。

| 確認したいこと | 0.2.1の記録 |
| --- | --- |
| 画像と設定の対応 | `timing.status` が `indeterminate` なら、シーンの不在やカメラの切り替わりなどの理由を `timing.reasons` に記録します。`unverified` でもキーを押した瞬間やGPUとの同期は保証できません。同じリソース内の変更は見逃すことがあります。 |
| 画像の色 | `image.source_format` は元の画像形式、`image.conversion` は色変換です。`image.status` が `indeterminate` なら、`image.reason` を参照し、画面の色を示す根拠としては扱わないでください。`unavailable` は画像を取得できなかった場合です。 |
| 保存結果 | `png_saved` が `true` ならPNGの書き込みと読み戻しに成功しています。`png_px` は取得時の寸法です。寸法だけでは保存成否は分かりません。3ファイルの成否は通知とログで確認します。 |

PNGはSDR表示向けです。HDR 2Dの設定とディスプレイへのHDR出力は別です。HDR出力の再現は未検証です。透明な部分の見え方はビューアの背景や合成方法でも変わります。

`image.status` の `prepared` は既知の条件でPNG用の処理をしたことを示します。HDR 2Dで線形の画像を取得した場合は、確認した形式に限ってsRGBへ変換します。画面との一致を実行時に測定する機能はありません。

### 設定値の範囲

- **`Configured values` は撮影時に読み取った設定値です。** 例えば `MSAA 2D` が `4x` でも、そのレンダラーが対応し、実際に4xで描画したかは分かりません。対応を調べるときは `Render` 欄と同じ起動時のGodotの警告を照合してください。警告がなくても適用の証明にはなりません。
- `settings.json` ではプロジェクト設定（`project_settings_with_overrides`）と実行中の `viewport` を比較できます。概要のMSAAは後者です。World・Camera・フォールバックの設定も分けて記録します。JSONの列挙値はGodot 4.8の数値です。参照の `null` は未設定、`unavailable` は取得不能です。
- ライトはルートと同じWorld3DのLight3Dノードが対象です。非表示を含み、別Worldは件数だけ残します。2Dは主に画像と共通描画設定を扱います。Light2D、内部ノード、RenderingServerで直接作られた光源、個別の材質やシェーダーパラメータは収集しません。
- 内部ノードとその配下は探索から除外します。現在のシーンやカメラが該当する場合は `excluded_internal` に対象を記し、該当する記録を `null` にします。描画済みの画像に映った内容は除去しません。
- `Visible in tree` はツリー上の表示状態です。点灯状況を調べるときは `lights.same_world` の `editor_only` と `distance_fade_*` も確認してください。設定値や灯数だけでは画面への寄与を判断できません。
- 記録のない項目も設定されている可能性があります。色補正用リソース、Glowマップ、Skyの内容、Compositorの効果、面光源の形状・範囲などは読みません。主な制約は `scope` にあります。
- 手動撮影時に同期処理が走ります。大きな画像やシーン、遅い保存先では一時的にゲームが止まることがあります。

## 撤去・配布前

ゲームを止め、Autoloadの登録を解除してから、`addons/renderer_sonar` だけを削除します。ほかのアドオンを含む `addons` 自体は残してください。プロジェクト外の記録は残ります。書き出したDebug版・Release版では観測を開始しませんが、登録やスクリプトは配布物に残り得ます。既に追跡済みの個人設定、Gitの強制追加、フォルダの直接圧縮は除外ファイルで保護できません。

---

## English quick start

Create `addons` beside `project.godot` if needed. Copy only the `renderer_sonar` folder from the `addons/` directory in the repository or distribution ZIP into it, including the two hidden files under `local/`. Register `res://addons/renderer_sonar/renderer_sonar.gd` under Project Settings → Globals → Autoload using an unused name. No activation in the Plugins tab is required. Run the game from Godot 4.8, check for **SONAR | Ready**, then press **F2** in the game. If it conflicts, edit `CAPTURE_KEY` and restart. The game still receives the key. The notice may flicker during successive captures.

Look under Pictures → Renderer Sonar → project name, or check the Output panel. To change the destination, create `addons/renderer_sonar/local/output.txt` with one existing absolute directory outside the project, then restart. Check cloud sync before capturing. Review images, names and paths before sharing the folder.

If you see **Not ready**, check the destination and log, then restart the game. For **Partial save** or **Save failed**, check each file's result in the log, free space and write permissions. A failed write can leave a file behind.

### Reading a 0.2.1 capture

Open `summary.md`, `screenshot.png` and `settings.json` together. Settings are sampled before drawing and the root viewport is read afterwards.

| Question | Fields in settings.json |
| --- | --- |
| Do the settings correspond to the image? | When `timing.status` is `indeterminate`, check `timing.reasons` for events such as a camera switch or missing scene. Even `unverified` cannot guarantee synchronization with the key press or GPU. Changes within a resource can go undetected. |
| How was colour handled? | See `image.source_format` and `image.conversion`. If `image.status` is `indeterminate`, check `image.reason` and avoid drawing conclusions about screen colours. The status `unavailable` means no image was obtained. |
| Did the PNG save? | `png_saved` reports successful writing and readback. `png_px` only gives the captured dimensions. Check the notification and log for the results of all three files. |

The PNG targets SDR viewing. HDR 2D and HDR display output are separate settings. Reproducing HDR display output is unverified. Transparent pixels can look different depending on the viewer's background and compositing.

An `image.status` of `prepared` means Sonar handled a known combination of settings and image format. It converts linear HDR 2D samples to sRGB for the verified formats. It does not compare the PNG with the screen at capture time.

**Configured values** report settings sampled at capture time. For example, MSAA 2D can read `4x` even if the renderer does not support it. Check the `Render` line against Godot warnings from the same run. Silence does not confirm that the effect was applied. The summary uses the running `viewport` for MSAA. Compare it with `project_settings_with_overrides` in the JSON.

Light counts include hidden nodes in the root World3D. Other worlds contribute counts only. `Visible in tree` describes scene-tree visibility. Inspect `editor_only` and `distance_fade_*` in `lights.same_world` for additional settings. These values cannot establish which lights affected the image.

An unassigned reference is `null`. Check `unavailable` for fields Sonar could not read. Omitted settings may still be configured. Exclusions include internal nodes, server-only lights, Light2D, materials, shader parameters, colour correction resources, glow maps, sky contents, compositor effects and area light shape and range. See `scope` for key limits.

Internal nodes and their descendants are skipped. A current scene or camera in such a branch is listed in `excluded_internal` and recorded as `null`. Anything already drawn can still appear in the screenshot.

Before distributing, stop the game, unregister the Autoload and remove only `addons/renderer_sonar`. Keep the parent `addons` folder. Exported games skip observation but may still contain the script. Existing snapshots remain outside the project.

## Captures from 0.2.0

If `sonar` in `settings.json` is `0.2.0`, keep these limits in mind.

- If `viewport.use_hdr_2d` is `true` and `renderer` is `forward_plus` or `mobile`, the PNG may look darker than the game. A brightness difference between PNGs alone is unreliable evidence of a renderer difference.
- With both HDR 2D and a transparent background enabled, the PNG may lose transparency.
- The summary omits area lights. Check `lights.same_world` for `AreaLight3D`. Before sharing, review the JSON for paths and settings of internal lights and cameras, as well as internal scene paths.
- The capture omits `editor_only` and distance fade settings. Lights with identical tree visibility can still affect the scene differently.
