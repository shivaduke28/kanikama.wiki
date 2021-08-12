KanikamaMonitorSetupはモニターなどに映される映像を動的にGIに反映させるためのセットアップを行うためのクラスです。

- モニター１つにつき１つ配置してください。
- Editorでのみ必要なので、GameObjectのタグを`EditorOnly`にしてください。
- `Assets/Kanikama/Prefabs/KanikamaMonitor.prefab`にアタッチされています。

|メンバ|型|説明|
|-|-|-|
|captureCamera|`Camera`|キャプチャするためのカメラを指定します。|
|gridRendererPrefab|`Renderer`|モニターの分割に合わせて配置するRendererのprefabを指定します。通常のQuadモニターの場合は、発光マテリアルがセットされたQuadが想定されています。`Kanikama/Prefabs/MonitorGridRenderer.prefab`が使用できます。|
|monitorRenderer|`Renderer`|GIに寄与させたいモニターのRendererを指定します。|
|partitionType|`PartitionType`|モニターの分割方法を指定します。|
|cameraDetailSettings|`CameraDetailedSettings`|モニターに対するカメラの相対位置を指定します。|
|gridRenderers|`List<Renderer>`|モニターの分割に合わせて自動で配置されたgridRendererPrefabのインスタンスの配列です。|
