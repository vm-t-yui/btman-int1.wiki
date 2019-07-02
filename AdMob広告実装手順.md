### ・「GoogleMobileAds.unitypackage」をインポート
ツールバーのAsset → Import Package → Custom Package...よりダウンロードしてきたプラグインを選択  
  
### ・「google_play_services」をコピー
C:\Users\名前\AppData\Local\Android\Sdk\extras\googleに入っている「google_play_services」を  
Assetフォルダ → Plugins → Android にコピーする  
  
### ・依存関係を設定（ここはよくわからん）
ツールバーのAsset → Play Services Resolver → Android Resolver → Resolveを実行  
  
### 
Pluginsファイルに入っているAndroidManifest.xmlの以下の部分の、valueに入れる値をアプリIDに変更  
`Android用アプリID：”ca-app-pub-7073050807259252~7297201289”`  
`IOS用アプリID    ："ca-app-pub-7073050807259252~7875785788"`
  
android:name="com.google.android.gms.ads.APPLICATION_ID"  
android:value="[ADMOB APPLICATION ID]"/>  