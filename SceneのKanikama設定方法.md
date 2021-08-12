# KanikamaSceneDescriptorを配置する

パス：`Assets/Kanikama/Prefabs/KanikamaSceneDescriptor.prefab`

このオブジェクトはSceneのカニカマの設定をするためのオブジェクトであり、
Sceneにひとつだけ配置してください。
`EditorOnly`タグがついているためビルドには含まれません。

Reflection関係のエラーが出る場合、
`Assets/Kanikama/Scripts/Udon/`ディレクトリに入っているUdonアセットを一つ選択して、
Udonプログラムを**Compile All UdonSharp Programs**ボタンを押すと治るかもです。


# ライトの設定

ランタイムでGIへの影響を変更したいライトオブジェクトがある場合は、
KanikamaSceneDescriptorオブジェクトのインスペクターから**Lights**プロパティに登録します。

指定したライトは**Mixed**モードまたは**Baked**モードである必要があります。

# 発光マテリアルの設定

ランタイムでGIへの影響を変更したい発光マテリアルを使うオブジェクト（＝レンダラー）がある場合は、
KanikamaSceneDescriptorのインスペクターから**Emissive Renderers**プロパティに登録します。

発光マテリアルは以下の条件を満たす必要があります。

- `_EMISSIVE` シェーダーキーワードが定義されている。
- `Color`型の`_EmissionColor`プロパティが定義されている。

例えば、Unityに最初から入っているStandardシェーダーや、Kaniakma_Standardシェーダーが該当します。
これらのシェーダーを使う場合、`_EmissionColor`を黒（`(0,0,0,1)`）にすると、`_EMISSIVE`キーワードが消えるので、
少しだけ明るくしておいてください。


※イケてない仕様なのでもう少し柔軟に使えるように改善する予定です。





# 環境光（Ambient Light）の設定

ランタイムで環境光のGIへの影響を変更したい場合は、
KanikamaSceneDescriptorオブジェクトのインスペクターから**Is Ambient Enable**プロパティにチェックを入れます。
