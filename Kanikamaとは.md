## Kanikamaとは

Kanikamaは事前に複数のライトマップをベイクしておきランタイムでそれらを合成することで、
簡易的なRealtimeGIを行うためのライブラリです。

参考
- https://note.com/wata_pj/n/n612f66466313
- https://phi16.hatenablog.com/entry/2021/05/29/204643
- Realtime Rendering 第４版


## ワークフロー

[<img src="https://user-images.githubusercontent.com/45098240/128225774-7a67645b-bacf-4cca-91ff-f123177a9166.png" width="1331">](https://user-images.githubusercontent.com/45098240/128225774-7a67645b-bacf-4cca-91ff-f123177a9166.png)



### ベイク処理（VRCとは独立したEditor拡張）
1. 光源ごとにライトマップをベイクする
2. ベイクしたライトマップをTexture2DArrayにまとめる
3. Texture2DArrayを合成するCustomRenderTextureとCompositeMaterialを作る

### ランタイム（Udonで実装）

#### Scene開始時
1. Sceneの開始時にKanikamaProviderがCustomRenderTextureをGIの影響を受けたい対象（Receiver）に配る


#### 毎フレーム
1. UdonのKanikamaCompositorが光源を参照して光量をCompositMaterialに渡す
2. CompositeMaterialが渡された光量を元にTexture2DArrayを合成してCustomRenderTextureを更新する
3. カニカマを使ったライティングがKaniakama/Standardシェーダーで実行される


