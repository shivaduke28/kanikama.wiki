

# 1. UnityPackageのインポート

Unityプロジェクトに以下の順番でUnityPackageをインポートしてください。

1. [VRC SDK3](https://vrchat.com/home/download)
2. [UdonSharp](https://github.com/MerlinVR/UdonSharp)
3. [Kanikama](https://github.com/shivaduke28/kanikama/releases)


# 2. Unityプロジェクトの設定


Unityエディターのメニューから
```
Edit > Project Settings > Player > Other Settings > Lightmap Encoding 
```
の項目を**High Quality**にしてください。
(Middle Qualityだと現在動作しません。対応したい。）



# 3.Lighting Settingsの設定


```
Window > Rendering > Light Settings
```
からLighting Settingsウィンドウを表示します。


## Realtime Lighting
**Realtime Global Illumination**のチェックを外します。（共存できるかも。要検証）

## Mixed Lighting

**Baked Global Illumination** の項目にチェックを入れます。Lighting Modeはどれでもいいはず（多分）。

## Lightmapping Settings


**Lightmapper**を以下の目的に応じて選択します。
| ライトマッパー | 説明 |
|----|----|
| Progressive CPU | 精度が高いですが、時間がかかります。|
| Progressive GPU |  速いですが正確ではないです。簡単な動作確認時にのみ使うことをお勧めします。|
| Enlighten | Progressive CPUと同様に精度が高いですが、時間がかかります。|

その他細かいパラメータなどはいい感じに設定してください。


# 4. カニカマの設定

[SceneのKanikama設定方法](https://github.com/shivaduke28/kanikama/wiki/Scene%E3%81%AEKanikama%E8%A8%AD%E5%AE%9A%E6%96%B9%E6%B3%95) を参照してください。


# 5. ベイク

```
Window > Kanikama
```
からKanikamaウィンドウを開きます。
KanikamaSceneDescriptorオブジェクトを選択して、Bakeボタンを押すことでベイクが実行されます。

ベイクが完了すると、
Sceneの`.unity`ファイル保存されているディレクトリに`{Scene名}_Kanikama`というフォルダが生成されます。


# 6. KanikamaCompositorの設定


## KanikamaCompositorを配置する
パス：Assets/Kanikama/Prefabs/KanikamaCompositor.prefab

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

## 7. Receiverの設定

パス：`Assets/Kanikama/Shaders/Standard/Kanikama_Standard.shader`

カニカマでベイクしたライトマップを受け取るには、カニカマに対応したシェーダーを使う必要があります。
本パッケージにはUntyの提供するStandardシェーダーを拡張した`Kanikama/Standard`シェーダーが含まれています。


## 8. KanikamaProviderの設定

パス：`Assets/Kanikama/Profabs/KanikamaProvider.prefab` 

KanikamaProviderは合成されたライトマップをReceiverに配るUdonスクリプトです。
Sceneに１つだけ配置する想定です。

|Property|説明|
|----|----|
|Kanikama Maps| 合成マテリアルの出力先のCustomRenderTextureをセットします。`KL-comp-{数字}.asset`という名前のCustomRenderTextureを全てセットしてください。|
|Receivers|カニカマの影響を受けるレンダラーを全てセットしてください。|

## 9. ランタイムでの動作方法

- ライトはライトの色と明るさをアニメーションやUdonから調整してください。
- 発光マテリアルは、`_EmissiveColor`パラメータを変更するとKanikamaも更新されます。
- モニターは勝手に更新されます。
- 環境光は、KanikamaCompositorのAmbientIntensityを変更してください。


