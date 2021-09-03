## KanikamaSceneDescriptorを配置する

`Assets/Kanikama/Prefabs/KanikamaSceneDescriptor.prefab`をSceneに配置してください。

[KanikamaSceneDescriptor](https://github.com/shivaduke28/kanikama/wiki/Kanikama.EditorOnly.KanikamaSceneDescriptor)はKanikamaGIの設定を行うためのオブジェクトです。必ずSceneにひとつだけ配置してください。`EditorOnly`タグがついているためビルドには含まれません。

![scene_descriptor](https://user-images.githubusercontent.com/45098240/129405432-32eaf734-446e-4528-85d6-c43c228f1d67.png)

## ライトの設定

ランタイムでGIへの影響を変更したいライトオブジェクトがある場合は、
KanikamaSceneDescriptorのインスペクターから**Lights**プロパティに登録します。

指定したライトは**Mixed**モードまたは**Baked**モードである必要があります。

## 発光マテリアルの設定

ランタイムでGIへの影響を変更したい発光マテリアルを使うオブジェクト（＝レンダラー）がある場合は、
KanikamaSceneDescriptorのインスペクターから**Emissive Renderers**プロパティに登録します。

発光マテリアルは以下の条件を満たす必要があります。

- `_EMISSION` シェーダーキーワードが定義されている。
- `Color`型の`_EmissionColor`プロパティが定義されている。

例えば、Unityに最初から入っているStandardシェーダーや、Kaniakma_Standardシェーダーが該当します。
これらのシェーダーを使う場合は以下の点に注意してください。
- `Emission`にチェックを入れる
- `_EmissionColor`を黒（`(0,0,0,1)`）よりも明るい色にする
- Global IlluminationはBakedにしてください。

[![Image from Gyazo](https://i.gyazo.com/c0b2e6c798b7fe10d2a155372d5f4630.png)](https://gyazo.com/c0b2e6c798b7fe10d2a155372d5f4630)

自作シェーダーにキーワードを追加したい場合はプロパティに以下を追加します。
```hlsl
[Toggle(_EMISSION)] _Emission("Emission", Float) = 0
```

## モニター
モニターのセットアップの方法は以下を参照してください。
[モニターの設定](https://github.com/shivaduke28/kanikama/wiki/%E3%83%A2%E3%83%8B%E3%82%BF%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A)

セットアップが完了したら、KanikamaSceneDescriptorのMonitorSetupsプロパティにKanikamaMonitorSetupオブジェクトを登録してください。


## 環境光（Ambient Light）の設定

ランタイムで環境光のGIへの影響を変更したい場合は、
KanikamaSceneDescriptorのインスペクターから**Is Ambient Enable**プロパティにチェックを入れます。
