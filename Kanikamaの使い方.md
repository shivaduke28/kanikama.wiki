

# 1. UnityPackageのインポート

Unityプロジェクトに以下の順番でUnityPackageをインポートしてください。

1. VRC SDK3
2. UdonSharp
3. Kanikama


# 2. Unityプロジェクトの設定


Unityエディターのメニューから
```
Edit > Project Settings > Player > Other Settings > Lightmap Encoding 
```
の項目を**High Quality**にしてください。
(Middle Qualityだと現在動作しません。対応したい。）



# 3.Lighting Settingsの設定


```
Window > Rendering > Light Settings
```
からLighting Settingsウィンドウを表示します。


## Realtime Lighting
**Realtime Global Illumination**のチェックを外します。（共存できるかも。要検証）

## Mixed Lighting

**Baked Global Illumination** の項目にチェックを入れます。Lighting Modeはどれでもいいはず（多分）。

## Lightmapping Settings


**Lightmapper**を以下の目的に応じて選択します。
| ライトマッパー | 説明 |
|----|----|
| Progressive CPU | 精度が高いですが、時間がかかります。|
| Progressive GPU |  速いですが正確ではないです。簡単な動作確認時にのみ使うことをお勧めします。|
| Enlighten | Progressive CPUと同様に精度が高いですが、時間がかかります。|

その他細かいパラメータなどはいい感じに設定してください。


# 4. カニカマの設定

[SceneのKanikama設定方法](https://github.com/shivaduke28/kanikama/wiki/Scene%E3%81%AEKanikama%E8%A8%AD%E5%AE%9A%E6%96%B9%E6%B3%95) を参照してください。


# 5. ベイク

```
Window > Kanikama
```
からKanikamaウィンドウを開きます。
KanikamaSceneDescriptorオブジェクトを選択して、Bakeボタンを押すことでベイクが実行されます。


# 6. 合成オブジェクトの設定


