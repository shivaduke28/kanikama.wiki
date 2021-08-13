## KanikamaCompositorの配置
パス：Assets/Kanikama/Prefabs/KanikamaManager.prefab

このオブジェクトはSceneの内のライト、発光マテリアル、モニターなどの状態を見て動的にライトマップを合成します。
Sceneにひとつだけ配置されることが想定されています。

|Property|説明|
|----|----|
|Materials| ベイクにより生成された合成マテリアルをセットします。`KL-mat-comp-{数字}`という名前のマテリアルを全てセットしてください。|
|Lights|KanikamaSceneDescriptorのLights設定したライトと同じものを同じ順番で設定します。|
|EmissiveRenderers|KanikamaSceneDescriptorのEmissiveRenderersと同じものを同じ順番で設定します。|
|CaptureSamplers|KanikamaSceneDescriptorのMonitorSetupsに対応するCaptureSamplerを同じ順番で設定します。|
|Is Ambient Enable|KanikamaSceneDescriptorと同じにします。|
|Ambient Intensity|これはランタイムでいじるパラメータなので何でもいいです。|

## Receiverの設定

パス：`Assets/Kanikama/Shaders/Standard/Kanikama_Standard.shader`

カニカマでベイクしたライトマップを受け取るには、カニカマに対応したシェーダーを使う必要があります。
本パッケージにはUntyの提供するStandardシェーダーを拡張した`Kanikama/Standard`シェーダーが含まれています。


## KanikamaProviderの設定

KanikamaManager.prefabにKanikamaCompositorと一緒にアタッチされているので、それを使います。
KanikamaProviderは合成されたライトマップをReceiverに配るUdonスクリプトです。
Sceneに１つだけ配置する想定です。

|Property|説明|
|----|----|
|Kanikama Maps| 合成マテリアルの出力先のCustomRenderTextureをセットします。`KanikamaMap_{数字}.asset`という名前のCustomRenderTextureを全てセットしてください。|
|Receivers|カニカマの影響を受けるレンダラーを全てセットしてください。|

## ランタイムでの動作方法

- ライトはライトの色と明るさをアニメーションやUdonから調整してください。
- 発光マテリアルは、`_EmissiveColor`パラメータを変更するとKanikamaも更新されます。
- モニターは勝手に更新されます。
- 環境光は、KanikamaCompositorのAmbientIntensityを変更してください。

KanikamaCompositorが集めてきた色情報はインスペクターのcolorsプロパティから確認することができます（変更はできません）
[![CompositeGIF](https://i.gyazo.com/a1d52b6ce2b92b5afeda4748434fb528.gif)](https://gyazo.com/a1d52b6ce2b92b5afeda4748434fb528)
