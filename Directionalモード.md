## 概要

UnityのディレクショナルモードをKanikamaGIに対しても使用することができます。

[ディレクショナルモード - Unity マニュアル](https://docs.unity3d.com/ja/2019.4/Manual/LightmappingDirectional.html)

- Directionalモードを使用すると、KanikmaGIがノーマルマップの影響を受けるようになります。
- 通常のライトマップに加えてDirectionalマップが必要になるため、シーンの容量が増加します。
- DirectionalモードはRenderTextureやCustomRenderTextureを使った合成と併用できません。


Directionalモードオフ

[![Image from Gyazo](https://i.gyazo.com/358c2be647cfd77c74da7867f6b0a6a5.png)](https://gyazo.com/358c2be647cfd77c74da7867f6b0a6a5)

Directionalモードオン

[![Image from Gyazo](https://i.gyazo.com/694d3d9f1914ed42c20bbe76c9e362a0.png)](https://gyazo.com/694d3d9f1914ed42c20bbe76c9e362a0)

## 手順

まず以下の手順でシーンのDirectionalモードをオンの状態にします。
```
Window > Rendering > Lighting Settings
```
からLighting Settingsウィンドウを開き、`Lightmapping Settings > Directional Mode` の項目を**Directional Mode**に指定します。

[![Image from Gyazo](https://i.gyazo.com/19c29fa6689bc6d507a958ec702e11ad.png)](https://gyazo.com/19c29fa6689bc6d507a958ec702e11ad)


次に、Kanikama BakeウィンドウでDirectionalモードにチェックを入れてベイクを行います。

[![Image from Gyazo](https://i.gyazo.com/110b216ca0b9212bd36874927164eb1c.png)](https://gyazo.com/110b216ca0b9212bd36874927164eb1c)


すると、ライトマップに加えて、DirectionalマップのTexture2DArrayが生成されます。

[![Image from Gyazo](https://i.gyazo.com/8c80e8811ec5c6ea8521e135d18ee229.png)](https://gyazo.com/8c80e8811ec5c6ea8521e135d18ee229)

生成されたマップはKanikamaMapArrayProviderのDirectional Lightmap Arraysにセットします。

[![Image from Gyazo](https://i.gyazo.com/f1223951a9d45725543d0fc3aad4f681.png)](https://gyazo.com/f1223951a9d45725543d0fc3aad4f681)

レシーバーのマテリアル設定で、KanikamaModeを`Directional`モードに変更します。

[![Image from Gyazo](https://i.gyazo.com/b5aecd3a62c1152fd5b1ca20a8ad9776.png)](https://gyazo.com/b5aecd3a62c1152fd5b1ca20a8ad9776)

