```
Window > Kanikama > Bake
```
からKanikama Bakeウィンドウを開きます。

Sceneに配置したKanikamaSceneDescriptorオブジェクトを選択して、
Bakeボタンを押すことでベイクが実行されます。

- 基本的に全部ベイクしておけば問題ないです。
- ベイク後に特定の光源だけ変更した場合は個別ベイクができます。
- Generate Assetsを実行しないと、ランタイムで使用されるアセットは更新されないので基本的にチェックをいれてください。
- カニカマ以外の光源が存在しない場合でも、Bake without Kanikamaはチェックを入れた方がいいです。（Sceneのライトマップを暗くする必要があります）

![image](https://user-images.githubusercontent.com/45098240/129415297-fdf1ec5f-8c07-4ffe-84aa-c9e63507f858.png)


ベイクが完了すると、
Sceneの`.unity`ファイル保存されているディレクトリに`{Scene名}_Kanikama`というフォルダが生成されます。

![image](https://user-images.githubusercontent.com/45098240/129415555-fec8a519-6a0b-464c-b619-1390008e4e23.png)

tmp ディレクトリには光源ごとのライトマップが配置されています。
tmpフォルダの中身はすべてTexture2DArrayにコピーされているため、ランタイムでは使用しません。
削除しても問題ないですが、部分ベイク後のアセット生成時に再度使うため、基本的にはそのままにしておくとよいです。