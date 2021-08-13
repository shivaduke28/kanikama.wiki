## KanikamaSceneDescriptorを配置する

`Assets/Kanikama/Prefabs/KanikamaSceneDescriptor.prefab`をSceneに配置してください。

[KanikamaSceneDescriptor](https://github.com/shivaduke28/kanikama/wiki/Kanikama.EditorOnly.KanikamaSceneDescriptor)はKanikamaGIの設定を行うためのオブジェクトで、必ずSceneにひとつだけ配置してください。`EditorOnly`タグがついているためビルドには含まれません。


## ライトの設定

ランタイムでGIへの影響を変更したいライトオブジェクトがある場合は、
KanikamaSceneDescriptorオブジェクトのインスペクターから**Lights**プロパティに登録します。

指定したライトは**Mixed**モードまたは**Baked**モードである必要があります。

## 発光マテリアルの設定

ランタイムでGIへの影響を変更したい発光マテリアルを使うオブジェクト（＝レンダラー）がある場合は、
KanikamaSceneDescriptorのインスペクターから**Emissive Renderers**プロパティに登録します。

発光マテリアルは以下の条件を満たす必要があります。

- `_EMISSIVE` シェーダーキーワードが定義されている。
- `Color`型の`_EmissionColor`プロパティが定義されている。

例えば、Unityに最初から入っているStandardシェーダーや、Kaniakma_Standardシェーダーが該当します。
これらのシェーダーを使う場合、`Emission`にチェックが入っていても`_EmissionColor`が黒（`(0,0,0,1)`）になっていると`_EMISSIVE`キーワードが消えるという仕様になっているので、`_EmissionColor`にチェックを入れてください。

※イケてない仕様なのでもう少し柔軟に使えるようにしたいと思っています。

## 環境光（Ambient Light）の設定

ランタイムで環境光のGIへの影響を変更したい場合は、
KanikamaSceneDescriptorオブジェクトのインスペクターから**Is Ambient Enable**プロパティにチェックを入れます。
