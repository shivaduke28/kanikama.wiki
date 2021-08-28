## KanikamaGIに対応するカスタムシェーダーの要件

KanikamaGIが提供するライトマップを使用するにはシェーダーがKanikamaGIに対応する必要があります。
[KanikamaComposite.hlsl](https://github.com/shivaduke28/kanikama/blob/main/Kanikama/Assets/Kanikama/Shaders/CGIncludes/KanikamaComposite.hlsl)というファイルに、合成用の処理が書かれているので、それを読んだり改変したりしてください。

## Kanikama/Standardシェーダー

`Kanikama/Standard`シェーダーはUnityのStandardシェーダーにKanikamaGIが提供するライトマップを参照する機能を付け加えたシェーダーです。
- Standardシェーダーのすべての機能を含んでいるため、KanikamaGIでない静的なGI、リアルタイムライティング、リフレクションプローブとKanikamaを併用することが可能です。

