KanikamaSceneDescriptorはSceneのKanikamaGIの設定を記述するクラスです。

- `Assets/Kanikama/Prefabs/KanikamaSceneDescriptor.prefab`にアタッチされています。
- Sceneにひとつだけ配置してください。複数配置した場合、２つ目以降は動作しません。
- Scene内のKanikamaGIとして機能させたいすべての光源を指定してください。
- Editorでのみ必要なので、GameObjectのタグを`EditorOnly`にしてください。

|メンバ|型|説明|
|-|-|-|
|lights| `List<Light>` |動的にColorとIntensityを変更したいライトを指定します。対象のLightオブジェクトはBakedまたはMixedにする必要があります。|
|emissiveRenderers| `List<Renderer>` |動的に発光度合いを変更したいマテリアルがセットされているRendererを指定します。|
|monitors| `List<KanikamaMonitorSetup>` |映像をGIに反映させたいモニターのSetupクラスを指定します。（詳細は＊＊＊を参照）|
|isAmbientEnable|`bool`|環境光をKanikamaGIとして動的に変更したい場合はチェックします。|
