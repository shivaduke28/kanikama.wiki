カニカマ光源の色を集めるクラスです。

- Sceneに１つ配置し、光源をインスペクターから登録します。
- 登録する光源の情報はKanikamaSceneDescriptorと同じものにします。
- 自動で転写してほしいですね・・・


シリアライズフィールド
|型|名前|説明|
|--|--|--|
| Light[] | lights| カニカマなライトを指定します。 |
|Renderer[] |  emissiveRenderers | カニカマな発光するレンダラーを指定します。|
|KanikamaColorSampler[] | colorSamplers |カニカマなモニターに付随するKanikamaColorSamplerを指定します。|
| bool | isAmbientEnable | 環境光をカニカマにする場合はチェックします。 |
|Color | ambientColor | 環境光です。外部から更新してください。 | 
| Vector4[] | colors | 現在の色情報です。デバッグ用にシリアライズしていますが、ユーザーが直接変更することはできません。 Collect()メソッドを実行することで更新されます。MaterialPropertyBlockがColor[]に対応していないのでVector4[]になっています。 |


|メソッド|説明|
|---|---|
|void Collect() | 光源の現在の色を収集し、colorsを更新します。無駄なコールを防ぐために1Fに一度しか実行されないようになっています。そのため、他のアニメーションや別Udonなどによる光源の色の更新が確実に終わった状態で実行するようにしてください。|
|Vector4[] GetColors() | colorsの**参照**を返します。外部クラスはStartなどでこのメソッドを一度だけ実行し、返り値の参照を保持します。その後は必要に応じてCollectを実行してから、参照の中身を使用することで最新の色情報を使用することができます。|


KanikamaGIに渡される色がどのようにして決定されるかはこのクラスが責務を負っています。
詳細はコードを読むことで把握できます。

光源の色を外部から変更する場合は以下のようにします。

- ライトはライトの色と明るさをアニメーションやUdonから調整してください。
- 発光マテリアルは、`_EmissiveColor`パラメータを変更するとKanikamaも更新されます。
- モニターは勝手に更新されます。
- 環境光は、KanikamaCompositorのAmbientIntensityを変更してください。


