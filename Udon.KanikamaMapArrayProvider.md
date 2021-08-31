ベイクで生成されたテクスチャ配列と色情報をレンダラーに配るクラスです。

```
Kanikama/Prefabs/KanikamaMapArrayProvider.prefab
```


[合成モード](https://github.com/shivaduke28/kanikama/wiki/%E5%90%88%E6%88%90%E3%83%A2%E3%83%BC%E3%83%89) のうち、以下のいずれかを使用する場合に使います。
- Array
- Array (Directional)

RenderTextureやCustomRenderTextureを使用する場合は、代わりに[KanikamaMapProvider](https://github.com/shivaduke28/kanikama/wiki/Udon.KanikamaMapProvider)を使用してください。

本クラスはCameraと同じGameObjectにアタッチされている必要があります。
このクラス自体にはCameraのレンダリング結果は不要なので、必要が無い場合はCameraの出力結果は1x1のRenderTextureにすることで負荷を最低限に抑えることができます。

毎フレーム、OnPreCullのタイミングで [KanikamaColorCollector](https://github.com/shivaduke28/kanikama/wiki/Udon.KanikamaColorCollector) クラスを使用して色を収集し、レンダラーに配ります。


|型|名前|説明|
|-|-|-|
|Texture[] | lightmapArrays|ベイクで生成されたテクスチャ配列をセットします。シェーダーには`_LightmapArray`という名前で付与されます。|
|Texture[] | directionalLightmapArrays|Directionalモードを使用刷る場合は、Directionalマップのテクスチャ配列をセットします。シェーダーには`_DirectionalLightmapArray`という名前で付与されます。|
|int|lightMapCount| テクスチャ配列にライトマップが何枚入っているかを指定します。`_LightmapCount`という名前でシェーダーに渡されます。|
|KanikamaColorCollector |colorCollector | 色の収集はこのクラスに任せます。ColorCollectorの光源情報とライトマップの情報の間には整合性が取れていないといけません。|
|Renderer[] | receivers |ライトマップを受け取るレンダラーを指定します。レンダラーのシェーダーはカニカマのArrayモードに対応している必要があります。|

レシーバーへのテクスチャ配列の提供はStartで一度だけ行います。ライトマップのテクスチャ配列が複数ある場合、どのライトマップを配るかは `Renderer.lightmapIndex` を参照し、付与はMaterialPropertyBlockを使用します。
