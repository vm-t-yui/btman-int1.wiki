Mac版iOSデータ転送手順
-----------
### 1. Xcodeをダウンロード
StoreでXcodeをダウンロード
### 2. iPhone接続
iPhoneに接続し、  
設定→一般→プロファイルとデバイス管理→デベロッパAPP→許可でデータ転送を許可させる  
### 3. iOS端末にデータ転送
UnityでSymlink Unity librariesにチェックを入れて、iOSビルドをし、  
ビルドファイルの中の**Unity-iPhone.xcodeproj**をダブルクリックするとXcodeが自動的に開く。  
開いたら、左上のUnity-iPhoneを押し、Signingの中のTeamがNoneになっているので自分のアカウントを追加して設定する。  
 **(毎回Noneになっているので毎回設定する。しないとエラーが出る)**  
設定し終わったら左上の再生ボタンをクリックで送信  