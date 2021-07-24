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


# モニターの設定

TopazChatなどのモニターをGIに影響させたい場合は、以下の手順で行います。

## KanikamaMonitor.prefabをSceneに配置する

パス：`Assets/Kanikama/Prefabs/KanikamaMonitor.prefab` 

Prefabは以下の構成をしています。
```
KanikamaMonitor
  |- MonitorSetup
  |  |- Anchor
  |- CaptureCamera
  |- Canvas
  |  |- RawImage
  |- CaptureSampler
```

### MonitorSetup

1. MonitorSetupオブジェクトのRendererプロパティに対象のモニターのRendererオブジェクトをセットします。
2. Partition Typeプロパティから分割方法を指定します。分割数が多いほど精密になりますが、ライトマップの数が増えるため、メモリ使用量が増えます。
3. Setup Light and Camera ボタンをクリックします。
  - Anchorオブジェクトの下にエリアライトが生成されます。
  - CaptureCameraオブジェクトがモニターの前に移動します。
4. KanikamaSceneDescriptorのインスペクターのMonitorSetupsプロパティにMonitorSetupオブジェクトをセットします。


### CaptureCamera

CaptureCameraはモニターの前に配置されてモニターの映像をRenderTextureに出力します。
そのため、出力先のRenderTexureのアスペクト比はモニターと同じである必要があります。
デフォルトでは16:9のものがセットされているので、別のアスペクト比のモニターをキャプチャする場合は
新しくRenderTextureを用意してください。

また、モニターが複数ある場合（現在の設計では最適化があまりできていません）は、モニターごとに個別のRenderTextureが必要です。


### Canvas/RawImage

CaptureCameraの出力先のRenderTextureを256x256にリスケールするために使われます。
ワールド内に配置する必要があるため、メインカメラに描画されないようにLayerを追加するなどしてください。

モニターが複数ある場合は、Canvasが重ならないように位置をしてください。


### CaptureSampler

Canvasを描画するカメラとその描画結果をサンプリングするUdonスクリプトがついています。
PartitionTypeには、MonitorSetupで指定した分割と同じ値を`int`で指定します。

| enum | int |
|----|----|
|Grid1x1 | 11|
|Grid2x2 | 22|
|Grid2x3 | 23|
|Grid3x3 | 33|
|Grid3x4 | 34|
|Grid4x4 | 44|




# 環境光（Ambient Light）の設定

ランタイムで環境光のGIへの影響を変更したい場合は、
KanikamaSceneDescriptorオブジェクトのインスペクターから**Is Ambient Enable**プロパティにチェックを入れます。
