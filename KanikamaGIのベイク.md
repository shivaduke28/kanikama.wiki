```
Window > Kanikama > Bake
```
からKanikama Bakeウィンドウを開きます。


- Sceneが保存されていないとベイクできません。
- LoadActiveSceneボタンを押すと、Sceneに配置されたKanikamaSceneDescriptorをロードしてくれます。
- KanikamaSettingsアセットはSceneにひとつ必要ですが、ベイク時の設定を保持するためのアセットなので、あまり重要なデータは含まれていません。
- 基本的に全部ベイクしておけば問題ないです。
- ベイク後に特定の光源だけ変更した場合は個別ベイクができます。
- Generate Assetsを実行しないと、ランタイムで使用されるアセットは更新されないので基本的にチェックをいれてください。
- カニカマ以外の光源が存在しない場合でも、Bake without Kanikamaはチェックを入れた方がいいです。（Sceneのライトマップを暗くする必要があります）

[![Image from Gyazo](https://i.gyazo.com/9663a8a68b34ac86b514ab5c89851e63.png)](https://gyazo.com/9663a8a68b34ac86b514ab5c89851e63)

ベイクが完了すると、
Sceneの`.unity`ファイル保存されているディレクトリに`{Scene名}_Kanikama`というフォルダが生成されます。

![image](https://user-images.githubusercontent.com/45098240/129415555-fec8a519-6a0b-464c-b619-1390008e4e23.png)

tmp ディレクトリには光源ごとのライトマップが配置されています。
tmpフォルダの中身はすべてTexture2DArrayにコピーされているため、ランタイムでは使用しません。
削除しても問題ないですが、部分ベイク後のアセット生成時に再度使うため、基本的にはそのままにしておくとよいです。

### Asset Creation

[合成モード](https://github.com/shivaduke28/kanikama/wiki/%E5%90%88%E6%88%90%E3%83%A2%E3%83%BC%E3%83%89)によって、生成する必要のあるアセットが異なります。