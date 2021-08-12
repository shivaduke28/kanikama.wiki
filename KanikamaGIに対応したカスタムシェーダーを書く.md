## KanikamaGIに対応するカスタムシェーダーの要件

KanikamaGIが提供するライトマップを使用するにはシェーダーがKanikamaGIに対応する必要があります。

- シェーダーは`_Lightmap`という名前のTexture2D型のプロパティを持っている必要があります。
- テクスチャは`KanikamaProvider`クラスによってMaterialPropertyBlockを経由して提供されるため、`PerRendererData`属性をつけることが推奨されます。
- `_Lightmap`のuvは通常のライトマップと同様に`appdata.uv2`と一致します。


## Kanikama/Standardシェーダー

`Kanikama/Standard`シェーダーはUnityのStandardシェーダーにKanikamaGIが提供するライトマップを参照する機能を付け加えたシェーダーです。
- Standardシェーダーのすべての機能を含んでいるため、KanikamaGIでない静的なGI、リアルタイムライティング、リフレクションプローブとKanikamaを併用することが可能です。

---

### 詳しい人向けのコメント

KanikamaGIは現状、ライトマップのDirectionalモードに対応していません。Directionalマップの中身はベイク時の主方向のようなもののはず（ref: https://forum.unity.com/threads/lighting-in-unity-gdc2015-talk.319188/ ）ですが、厳密な計算式やランタイムでのそれらの良い合成方法がわからなかったからです。

KanikamaGIではライトマップを合成するシェーダー（Kanikama/Composite）とオブジェクトのシェーディングを行うシェーダー（Kanikama/Standard）は別々にしています。これはレシーバー側の数に比例して合成時のテクスチャサンプリング数が増えるのを防ぐことと、KanikamaGIに対応するシェーダーの実装を容易にしたい、という意図があります。

レシーバーの数が決まっていてワンオフの実装を行える状況であれば、合成とシェーディングをひとつのシェーダーで行い、シェーディング時に
- ライトの色と明るさ
- ライトマップの色
- Directionalマップの角度

を元に、光源ごとにハーフランバートの計算を行うことで、各光源ごとのDirectionalマップの情報を反映させることが可能なように思われます。