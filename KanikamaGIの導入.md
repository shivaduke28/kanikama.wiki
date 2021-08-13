## 1. UnityPackageのインポート

Unityプロジェクトに以下の順番でUnityPackageをインポートしてください。

1. [VRC SDK3](https://vrchat.com/home/download)
2. [UdonSharp](https://github.com/MerlinVR/UdonSharp)
3. [KanikamaGI](https://github.com/shivaduke28/kanikama/releases)


## 2. Project Settings

```
Edit > Project Settings > Player > Other Settings > Rendering
```
の欄で以下の設定を確認してください。

- Color Space: **Linear**にしてください。
- Lightmap Encoding : **High Quality**にしてください。(Middle Qualityだと現在動作しません。対応したい。）

## 3.Lighting Settings

```
Window > Rendering > Light Settings
```
からLighting Settingsウィンドウを表示します。


### Realtime Lighting
**Realtime Global Illumination**のチェックを外します。（共存できるかも。要検証）

### Mixed Lighting

**Baked Global Illumination** の項目にチェックを入れます。Lighting Modeはどれでもいいはず（多分）。

### Lightmapping Settings


**Lightmapper**を以下の目的に応じて選択します。
| ライトマッパー | 説明 |
|----|----|
| Progressive CPU | 精度が高いですが、時間がかかります。|
| Progressive GPU |  速いですが正確ではないです。簡単な動作確認時にのみ使うことをお勧めします。|
| Enlighten | Progressive CPUと同様に精度が高いですが、時間がかかります。|

その他細かいパラメータなどはいい感じに設定してください。

