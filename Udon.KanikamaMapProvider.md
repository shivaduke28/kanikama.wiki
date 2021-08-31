ライトマップをレンダラーに配るクラスです。

```
Kanikama/Prefabs/KanikamaMapProvider.prefab
```


以下のいずれかの[合成モード](https://github.com/shivaduke28/kanikama/wiki/%E5%90%88%E6%88%90%E3%83%A2%E3%83%BC%E3%83%89) を使用する場合にシーンに配置します。
- RenderTexture
- CustomRenderTexture

テクスチャ配列を使用する場合は、代わりに[KanikamaMapArrayProvider](https://github.com/shivaduke28/kanikama/wiki/Udon.KanikamaMapArrayProvider)クラスを使用してください。

本クラスはCameraと同じGameObjectにアタッチされている必要があります。
このクラス自体にはCameraのレンダリング結果は不要なので、必要が無い場合はCameraの出力結果は1x1のRenderTextureにすることで負荷を最低限に抑えることができます。

毎フレーム、OnPreCullのタイミングで [KanikamaColorCollector](https://github.com/shivaduke28/kanikama/wiki/Udon.KanikamaColorCollector) クラスを使用して色を収集します。
収集した色はマテリアルに渡されます。
マテリアルにセットされた合成用のシェーダーにより、ライトマップがRenderTexture/CutomRenderTextureに出力されます。


|型|名前|説明|
|-|-|-|
|Texture[] | compsiteTextures|ベイクで生成されたRenderTextureまたはCustomRenderTextureをセットします。|
|Material[] | compositeMaterials | ベイクで生成されたマテリアルをセットします。マテリアルにはライトマップを合成するシェーダーがセットされています。 |
|KanikamaColorCollector |colorCollector | 色の収集はこのクラスに任せます。ColorCollectorの光源情報とライトマップの情報の間には整合性が取れていないといけません。|
|Renderer[] | receivers |ライトマップを受け取るレンダラーを指定します。レンダラーのシェーダーはカニカマに対応している必要があります。|



レシーバーへのライトマップを提供はStartで一度だけ行います。ライトマップは `_Lightmap` という名前でTexture2D型で提供されます。ライトマップが複数ある場合、どのライトマップを配るかは `Renderer.lightmapIndex` を参照し、付与はMaterialPropertyBlockを使用します。
