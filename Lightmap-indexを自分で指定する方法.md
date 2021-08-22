### Lightmap Parameters
Lightmap ParametersのBake Tagというのでグルーピングができる。
https://docs.unity.cn/ja/2021.1/Manual/class-LightmapParameters.html



### 手順

Rendererの丸をつけてるところにLightmap Parametersというのがあって、何もしていなかったら、
Scene Default Parametersになっているはず。

![renderer-parameter](https://user-images.githubusercontent.com/45098240/130354273-216f7d61-4685-4bb2-bb3c-aebb79883da7.png)

Create new する

![image](https://user-images.githubusercontent.com/45098240/130354710-e7a1fabb-b7d4-44a7-99ed-8f8e1cd6e9dd.png)

LightmapGroup0という名前でBaked Tagを0にする。

![image](https://user-images.githubusercontent.com/45098240/130354766-fd193e1f-2c02-4caa-849c-395a9c63a150.png)

同じようにLightmapGroup1という名前でBaked Tagを1にしたものを作る。
Rendererにこれらのアセットをセットすると、それがグループ指定になる。

こんな感じでセットしてベイクする。

![image](https://user-images.githubusercontent.com/45098240/130355272-99aa2059-c09c-4568-b7ef-aad70325fe52.png)
![image](https://user-images.githubusercontent.com/45098240/130355281-cb12fe6d-17d4-4001-bbbd-74a9f9a5e1c4.png)

