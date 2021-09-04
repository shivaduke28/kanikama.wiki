### はじめに

Untiyでランタイムでライトの色をGI込みで変更したい場合、Unityの標準機能であるRealtimeGIを使うことができます。
RealtimeGIについては以下のリンクを参照してください。

- [Enlighten (非推奨) を使用したリアルタイムのグローバルイルミネーション - Unity マニュアル](https://docs.unity3d.com/ja/2019.4/Manual/realtime-gi-using-enlighten.html)
- [VRChatのワールドでRealTimeGIを扱う｜落雷｜pixivFANBOX](https://rakurai5.fanbox.cc/posts/1919059)

KanikamaGIはRealtimeGIを使わずにGI（厳密にはライトマップのみ）を更新する仕組みを提供します。RealtimeGIを触ったことがない場合は、**KanikamaGIを使う前にまずRealtimeGIを使ってみることを強くお勧めします。**

### 使い方

* [KanikamaGIのしくみ](https://github.com/shivaduke28/kanikama/wiki/KanikamaGI%E3%81%AE%E3%81%97%E3%81%8F%E3%81%BF)
* [KanikamaGI導入](https://github.com/shivaduke28/kanikama/wiki/KanikamaGI%E3%81%AE%E5%B0%8E%E5%85%A5)
* [Sceneのセットアップ](https://github.com/shivaduke28/kanikama/wiki/Scene%E3%81%AE%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97)
  * [モニターの設定（~v1.3.1）](https://github.com/shivaduke28/kanikama/wiki/%E3%83%A2%E3%83%8B%E3%82%BF%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A%EF%BC%88%EF%BD%9Ev1.3.1%EF%BC%89)
  * [モニターの設定（v1.4.0~）](https://github.com/shivaduke28/kanikama/wiki/%E3%83%A2%E3%83%8B%E3%82%BF%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A%EF%BC%88v1.4.0%EF%BD%9E%EF%BC%89)
* [KanikamaGIのベイク](https://github.com/shivaduke28/kanikama/wiki/KanikamaGI%E3%81%AE%E3%83%99%E3%82%A4%E3%82%AF)
* [KanikamaGIを動かす](https://github.com/shivaduke28/kanikama/wiki/KanikamaGI%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99)
  * [合成モード](https://github.com/shivaduke28/kanikama/wiki/%E5%90%88%E6%88%90%E3%83%A2%E3%83%BC%E3%83%89)
  * [Directinalモード](https://github.com/shivaduke28/kanikama/wiki/Directional%E3%83%A2%E3%83%BC%E3%83%89)


### その他
* [Kanikama Utility Window](https://github.com/shivaduke28/kanikama/wiki/Kanikama-Utility-Window)
* [KanikamaGIに対応したカスタムシェーダーを書く](https://github.com/shivaduke28/kanikama/wiki/KanikamaGI%E3%81%AB%E5%AF%BE%E5%BF%9C%E3%81%97%E3%81%9F%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%B7%E3%82%A7%E3%83%BC%E3%83%80%E3%83%BC%E3%82%92%E6%9B%B8%E3%81%8F)
* [Lightmap indexを自分で指定する方法](https://github.com/shivaduke28/kanikama/wiki/Lightmap-index%E3%82%92%E8%87%AA%E5%88%86%E3%81%A7%E6%8C%87%E5%AE%9A%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95)
* [アバターなどの動的オブジェクトへのライティング](https://github.com/shivaduke28/kanikama/wiki/%E3%82%A2%E3%83%90%E3%82%BF%E3%83%BC%E3%81%AA%E3%81%A9%E3%81%AE%E5%8B%95%E7%9A%84%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%B8%E3%81%AE%E3%83%A9%E3%82%A4%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0)
---

### Components

Kanikama.EditorOnly

- KanikamaSceneDescriptor
- KanikamaMonitorSetup
- KanikamaMonitor


Kanikama.Udon

- [KanikamaMapProvider](https://github.com/shivaduke28/kanikama/wiki/Udon.KanikamaMapProvider)
- [KanikamaMapArrayProvider](https://github.com/shivaduke28/kanikama/wiki/Udon.KanikamaMapArrayProvider)
- [KanikamaColorCollector](https://github.com/shivaduke28/kanikama/wiki/Udon.KanikamaColorCollector)
- [KanikamaColorSampler](https://github.com/shivaduke28/kanikama/wiki/Udon.KanikamaColorSampler)
- [KanikamaRealtimeSceneLight](https://github.com/shivaduke28/kanikama/wiki/Udon.KanikamaRealtimeSceneLight)
- [KanikamaRealtimeMonitorLight](https://github.com/shivaduke28/kanikama/wiki/Udon.KanikamaRealtimeMonitorLight)


Blogs
- [VRChatでランタイムでライトマップを合成する仕組みを作った](https://shiva-duke.hatenablog.com/entry/2021/08/16/211937)
- [VRChatでのカメラの描画順とイベント関数](https://shiva-duke.hatenablog.com/entry/2021/08/29/204203)