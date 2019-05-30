# LWRPとは？
LWRP(Light Weight Renderer Pipeline)とは、モバイル向けの軽量、高速を優先としたもの。
俺からしたら導入前と導入後は影が妙にリアルになったかな？くらいしかわからん。

### 導入手順
1. Window > PackageManager > AdvancedをクリックしてShow preview packagesへ > Render-pieplines.lightweightを選択して右上のInstallを押す
  
2. Asset > Create > Rendering > Lightweight Pipeline Assetでアセットを作成
  
3. Editor > Project Settings > Graphics > Script Render Pipelineにさっき作ったアセットを入れる
  
4. Editor > Render Piepeline > Update Project Materials To Lightweight Materials > Prosessを押す
  
5. Window > Rendering > Lighting > Mixed Lighting > Lighting Made を Subtractiveに

### もう詳しいことはこのサイト見て
[【 Unity道場 1月 LWRPとシェーダー】軽量レンダーパイプライン、Light Weight Renderer Pipeline…とは](https://www.slideshare.net/UnityTechnologiesJapan/190130unitydojyo-tatsuhiko-yamamura)  
  
[ライトウェイトレンダーパイプライン（LWRP） | Unity](https://unity.com/ja/lightweight-render-pipeline)