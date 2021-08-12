
## それっぽい図

[<img src="https://user-images.githubusercontent.com/45098240/128225774-7a67645b-bacf-4cca-91ff-f123177a9166.png" width="1331">](https://user-images.githubusercontent.com/45098240/128225774-7a67645b-bacf-4cca-91ff-f123177a9166.png)



### ベイク処理

ベイク処理はVRChatとは独立したEditor拡張になっています。

1. 光源ごとにライトマップをベイクします。
2. ベイクしたライトマップをTexture2DArrayにまとめます。
3. ライトマップ合成用のアセットとして、CustomRenderTextureとマテリアルを生成し、Texture2DArrayをセットします。

### ランタイム（Udonで実装）

#### Scene開始時
1. Sceneの開始時にUdonスクリプトの**KanikamaProvider**がCustomRenderTextureをGIの影響を受けたい対象（Receiver）に配ります。


#### 毎フレーム
1. Udonの**KanikamaCompositor**が`Update`メソッドで光源を取得してCompositMaterialに渡します。
2. CompositeMaterialは毎フレーム渡された光量を元にTexture2DArrayを合成してCustomRenderTextureを更新します。
3. 各シェーダーがCustomRenderTextureをライトマップとして使用してSceneがレンダリングされます。

