## KanikamaGIに対応するカスタムシェーダーの要件

KanikamaGIが提供するライトマップを使用するにはシェーダーがKanikamaGIに対応する必要があります。
[KanikamaComposite.hlsl](https://github.com/shivaduke28/kanikama/blob/main/Kanikama/Assets/Kanikama/Shaders/CGIncludes/KanikamaComposite.hlsl)というファイルに、合成用の処理が書かれているので、それを読んだり改変したりしてください。

Directionalモードの詳細については以下のリンクにあるスライドが参考になります。

[Lighting in Unity GDC2015 talk - Unity Forum](https://forum.unity.com/threads/lighting-in-unity-gdc2015-talk.319188/)



## Kanikama/Standardシェーダー

`Kanikama/Standard`シェーダーはUnityのStandardシェーダーにKanikamaGIが提供するライトマップを参照する機能を付け加えたシェーダーです。
- Standardシェーダーのすべての機能を含んでいるため、KanikamaGIでない静的なGI、リアルタイムライティング、リフレクションプローブとKanikamaを併用することが可能です。
- KanikamaModeとして、Single、Array、Directionalに対応しています。
  - Single: 外部から渡されたテクスチャを２枚目のライトマップとして使用します。
  - Array: 外部から渡されたテクスチャ配列とカラーの配列からその場でライトマップを合成します。
  - Directional: Arrayに加えてDirectionalマップの合成も行います。
