### Sceneを小分けする（要検証）

部屋ごとにSceneを用意してそれぞれベイクして、各シーンを配置したシーンをメインのシーンとして使う、みたいなのが一番スマートなように思う。
LightmapIndexが繰り上げになるので、対応が必要そう（一応配列のサイズを大きくすることで可能ではある）

---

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

### ベイク後

例えばLightmapGroup0でのみカニカマを使いたい場合は、LightmapGroup0に登録されているRendererのLightmap Indexをまず把握する。

![image](https://user-images.githubusercontent.com/45098240/130355733-d600c534-a8fb-4884-b574-2ff212d6e33a.png)

今回はlightmapIndexは1（Bake Tagで指定した値とは関係ないっぽい）
ベイクで生成されたアセットはこんな感じになっているはず（Compositeモードによってマテリアルが生成されてたりもします）で、
今回は`KanikamaTexArray_1`と`KanikamaDirTexArray_1`だけを使う。

![image](https://user-images.githubusercontent.com/45098240/130355773-81855bb7-5e7e-4828-a7f3-8e9cb468ffd5.png)



### Providerの設定
Receiverには、LightmapGroup0にしたレンダラーだけをセットし、
アセットの使わないところはnullにすることで、シーンに不要なライトマップを含まなくてよくなる。
![image](https://user-images.githubusercontent.com/45098240/130355869-66632679-1135-4757-9eee-520766659f29.png)



