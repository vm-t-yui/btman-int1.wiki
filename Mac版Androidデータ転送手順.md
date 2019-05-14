Mac版Androidデータ転送手順
-----------
### 1. adbコマンドを起動  
$vi ~/.bash_profileでbash_profileを開く  
export PATH=$PATH:/Users/tricore/Library/Android/sdk/platform-toolsを入力しEnter  
adbを入力してadb: command not foundが出なかったらオッケイ

### 2. Android端末にデータ転送
adbコマンド起動後、  
adb install **(必ずinstallの後に半角スペース)** を入力し、Enterを押さずにapkファイルをターミナルにドラッグ&ドロップしてEnter  
実行結果に **Success** の文字が見えたら完了  
apkファイルはデスクトップに置くと良さげ

