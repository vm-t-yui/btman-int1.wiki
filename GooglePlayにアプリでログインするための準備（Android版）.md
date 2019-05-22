1. GooglePlayGamesのプラグインをプロジェクトにインポート  
  
2. この時点で一度 Android Resolver > Force Resolveを実行  
  
3. Asset -> GooglePlayGames -> Plugin -> Android ->   
   GooglePlayGamesManifest.plugin -> AndroidManifest.xmlに下記を追記。  
   `<uses-permission android:name="android.permission.INTERNET"/>`  
  
4. ここで一旦ビルドする。  
  
5. Temp -> StagingArea -> res -> values -> strings.xmlに下記を追記。  
   `<string name="app_id">Application ID</string>`  
                               ↳ここにGooglePlayConsoleのアプリIDを入力  
  
6. 3で編集したAndroidManifest.xmlの<application>ブロック内に下記を追記。  
   `<meta-data android:name="com.google.android.gms.games.APP_ID"   
    android:value="@string/app_id" />`  
   `<meta-data android:name="com.google.android.gms.version" 
   android:value="@integer/google_play_services_version" />  `  
  
7. もう一度 Force Resolveを実行  
  
8. Window > Google Play Games > Setup > Android setup...をクリック。  
   開いたウィンドウのResources DefinitionにGooglePlayConsoleから取得して  
   きたリソースを入力。set upをクリック。  
  
とりあえずこれでGooglePlayGamesとかを使う準備はオッケーグーグル。  