# ☆ inf-notebook とは

beatmaniaIIDX INFINITASのリザルト画像を取得して、スコアなどを記録していくツールです。

***

**>> [inf-notebook-installer1.0.0.0.zip](https://github.com/kaktuswald/inf-notebook/releases/latest/download/inf-notebook-installer1.0.0.0.zip) <<**

**>> [最新リリース](https://github.com/kaktuswald/inf-notebook/releases/latest) <<**

***

# ☆ 更新内容(バージョン0.18.0.0)

## ノーツレーダーを実装

起動時にノーツレーダーを表示します。

![image](https://github.com/kaktuswald/inf-notebook/assets/20245808/ceca8576-b037-49a8-86fb-c9339cc329b9)

これまでのように統計画像を表示したい場合は、設定から切り替えてください。

![image](https://github.com/kaktuswald/inf-notebook/assets/20245808/5b65ec7b-917e-4720-98fc-4bb57d588bea)

レーダーのタブが新しくできました。

今のレーダー値がどの曲の平均で割り出ているのか(同じ曲の異なる難易度の重複なし)や、全譜面を対象にしたレーダー値上位50位を表示します。

![image](https://github.com/kaktuswald/inf-notebook/assets/20245808/dcd2b03d-c1a1-406d-a071-f5ebc5632758)
![image](https://github.com/kaktuswald/inf-notebook/assets/20245808/c65959d4-94a4-461c-b461-7af59cd0f24b)

> [!TIP]
> ノーツレーダー値はアーケードデータに準拠しているため、アーケードに存在しない曲・譜面は計算の対象になりません。
> 
> アーケードからデータを集計されている、**ノーツレーダーbotさん([Xアカウント](https://twitter.com/NotesRadarBot))** のご厚意に預っての機能提供になります。

## インストーラを追加

新しいリザルト手帳のインストール方法を追加しました。

圧縮ファイルを解凍して、infnotebook_installer.exeを実行してください。

![image](https://github.com/kaktuswald/inf-notebook/assets/20245808/eb96996a-1d8b-4834-bb53-1d49dc2a8e56)

インストール先を選択することができます。アップデートの際は、インストールされているフォルダを選択してください。

## 画像の表示をタブ分け

<img width="248" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/16f5b736-b52a-4c51-8330-ffcaf9aa7d4e">

### インフォメーション
起動時の状態やインフィニタスがローディングになったときに表示します。

<img width="187" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/e7c8a6a3-a735-4542-b3bd-6fd5193ddd11">
<img width="187" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/71051cbd-6a11-4a57-9fb6-312c1c8b2c97">
<img width="187" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/4bfcea64-e278-456e-a666-4cf43b32f28d">
<img width="187" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/3b619b00-5c1c-4277-8bd2-ff06b4e8f712">

### 統計
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/59f74488-fa70-404b-920a-3a817cbb06a4">

- 【カウント方式 切替】設定の「統計データの曲数」を切り替えて再集計します。
- 【表示内容 設定】設定ウィンドウの統計タブを開きます

### ノーツレーダー
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/11bb0272-a2d1-48c9-a4a0-6b0cb7daaf3c">

### スクリーンショット
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/fb24c7ef-abf2-446b-b663-0bb7045316ac">

- 【リザルトフォルダを開く】リザルト画像の保存先のフォルダを開きます。前バージョンからボタンの場所が移動しています。
- 【ライバル隠しフォルダを開く】ライバル欄をぼかしたリザルト画像の保存先のフォルダを開きます。前バージョンからボタンの場所が移動しています。

### 譜面記録
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/911a4bf8-9ff0-40c9-9190-892bd19b29b7">

- 【画像保存】表示している画像を保存します。
- 【譜面記録のポスト】(グラフタブのボタンと同一機能)表示している譜面の記録をポストするページを開きます。
- 【フォルダを開く】譜面記録画像の保存先のフォルダを開きます。

### グラフ
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/d9364560-e344-4fea-9db0-c80c01488310">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/e4d46d01-8851-4cdd-95d1-9e665224f02c">

【未作成】と出ているときは、文字あたりをクリックするとグラフ画像を作ります。

- 【画像保存】表示している画像を保存します。
- 【譜面記録のポスト】(グラフタブのボタンと同一機能)表示している譜面の記録をポストするページを開きます。
- 【フォルダを開く】グラフ画像の保存先のフォルダを開きます。

## リザルト関連のボタンの移動
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/b26b7d37-159b-45da-8b2c-5699248c039a">

いくつかのボタンの場所を移動しました。

最近のリザルトタブから対象のリザルトを選択して、ボタンを押してください。リザルトはCtrlやShiftを押しながらで複数選択できます。

    - 【画像保存】リザルトを画像ファイル保存します。
    - 【ライバル隠して保存】ライバル欄にぼかしを入れてリザルト画像をファイルに保存します。
    - 【ポスト】Xにポストします。
    - 【誤認識の通報】(設定の【画像の収集に協力する】が有効時)リザルト画像の切り抜きをクラウドにアップロードします。

## グラフ等のファイル保存する画像の文字に黒色の枠線をつけて、背景を透過

![image](https://github.com/kaktuswald/inf-notebook/assets/20245808/d4a41e8c-5867-4d8b-b7ee-cab5b205b7a9)
![image](https://github.com/kaktuswald/inf-notebook/assets/20245808/8ba68c33-3cff-4c20-8e19-9e93e105a9ed)
![image](https://github.com/kaktuswald/inf-notebook/assets/20245808/8b7772e4-7f11-495b-b916-60f40b3c1a64)

## recent.html内のレジェンダリア曲の文字色のデフォルト値を調整

exportフォルダにあるrecent.html(最近プレイした曲が出る)のレジェンダリア曲の文字色が暗い赤色だったので、紫色にしました。

## メニューを追加
<img width="744" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/f1adca1b-ca94-4efb-b64c-5164a8f87fe3">

# ☆ スクリーンショット
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/db0c44cd-9ead-4832-a303-083a84e3a75d">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/c230a75a-e469-4276-95e3-60bf811bcbc7">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/b1538c5f-51f6-47ef-8cd9-9384dd8c09a3">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/5c7c7f2d-a1ac-454d-b20c-9b188a818379">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/cb262012-f06a-4134-97f0-248076e859d5">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/22573936-6086-47d5-8121-4e7e395ae8a9">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/e6766666-d06e-41ee-990c-09f7c429dea5">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/78997503-ad49-4f99-984f-3c88e9e22f5e">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/9b72c901-3e8f-4b10-85c8-b5198404d926">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/5f9533f7-5ebc-46b9-9d61-11a1cc3a0fca">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/2b6df537-f0ca-413a-920b-a06258651743">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/81ae32e6-167f-4fa8-8cc7-1d0d47b55b7e">

<img width="255" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/b1d57599-1f6a-4cdb-a7dd-b72c3b580039">
<img width="255" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/b6d984d3-3663-420f-bbe2-3ae176c2805e">
<img width="255" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/65cd947d-530f-4ab4-9e87-814111c6d486">

<img width="406" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/c2e1686e-5d00-42f5-9789-d5fa7978fec2">
<img width="406" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/74dcd916-65bd-41ee-99cf-efe2c2177242">
<img width="406" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/8b9abeb2-d131-40e6-8e7c-129fb6fb347f">
<img width="406" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/21ba7335-10b3-4b0e-8966-65e0aeebe6b9">

# ☆ インストール
***
**>> [inf-notebook-installer1.0.0.0.zip](https://github.com/kaktuswald/inf-notebook/releases/latest/download/inf-notebook1.0.0.0.zip) <<**

圧縮ファイルを解凍して、infnotebook_installer.exeを実行してください。

![image](https://github.com/kaktuswald/inf-notebook/assets/20245808/eb96996a-1d8b-4834-bb53-1d49dc2a8e56)

インストール先を選択することができます。アップデートの際は、インストールされているフォルダを選択してください。

もしくは以下のリンクから圧縮ファイルをダウンロードして解凍してください。

**>> [最新リリース](https://github.com/kaktuswald/inf-notebook/releases/latest) <<**

***

# ☆ お気をつけください
***
INFINITASの「全画面表示の最適化を無効にする」が有効になっていると**正常に動作しません**。
***
![property](https://user-images.githubusercontent.com/20245808/206909128-f8cf09dd-9e80-4b8c-b782-32ff08f8fd02.png)

C:\Games\beatmania IIDX INFINITAS\game\app\\**bm2dx.exe**

C:\Games\beatmania IIDX INFINITAS\launcher\modules\\**bm2dx_er.exe**

C:\Games\beatmania IIDX INFINITAS\launcher\modules\\**bm2dx_launcher.exe**

**すべての**実行ファイルを右クリックメニューからプロパティを開いて

「互換性」タブの「全画面表示の最適化を無効にする」チェックを**外して**ください。

# ☆ 使い方
inf-notebookを起動した状態で、INFINITASをプレイしてください。

***
INFINITASが起動直後のローディング中・選曲画面・リザルト画面のときに

inf-notebookはINFINITASを見つけることができます。

inf-notebookがINFINITASを見つけると、「INFINITASを見つけました」とウィンドウに表示します。
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/4ba3de86-2536-4526-97c7-59d08b1ea1f8">
***

リザルトをすぐ閉じずに、**0.5秒くらいは表示させ**続けてください。

**ミッション**や**ビット獲得**のカットインが表示された場合は、表示が**消えてから**0.5秒程度の表示が必要です。

## ☆☆ 曲検索タブ
![musicsearch](https://github.com/kaktuswald/inf-notebook/assets/20245808/fe269efd-64d1-47bf-a0c2-e6223475d80d)

![曲削除](https://user-images.githubusercontent.com/20245808/221151837-d022c8fe-9590-44dd-900f-3a7959f25c1f.png)
![レコード削除](https://user-images.githubusercontent.com/20245808/221151842-8851f34e-af48-4794-b127-06cf433086b1.png)

バージョンと曲名を入力して該当する曲名を検索できます。

曲名を選択すると、プレイ履歴グラフを表示します。

- 選択しているプレイモードと譜面難易度でプレイデータがあるときのみ表示します。

- バージョン0.5.0.0以降でプレイしたことのある曲のみ表示します。

下には最終プレイした日付と、クリアタイプ・DJレベル・スコア・ミスカウントを最後に更新した日を表示します。

リストの選択した曲名の右クリックメニューから曲のデータの削除ができます(保存済みの画像ファイルは残ります)。

プレイモードと譜面難易度を選択していると、曲名の横のリストにこれまでの記録の日時がリストに出ます。

日時を選択することで、そのときのリザルトを表示します(リザルト画像が保存されている場合のみ可能)。

リストの選択した日時の右クリックメニューからリザルトデータの削除ができます(保存済みの画像ファイルは残ります)。

## ☆☆ ファイルに保存
今日のリザルトを表示している場合はそのリザルト画像をファイルに保存します。

resultsフォルダに保存されます。

グラフを表示している場合はそのグラフをファイルに保存します。

グラフはgraphsフォルダに保存されます。

## ☆☆ ライバルを隠す(+保存)

表示しているリザルトが今日のリザルトの場合は、ライバルとライバル挑戦状にぼかしを施します。

まだファイルに保存されていない場合は、ファイルに保存します。

filteredフォルダに保存されます。

表示しているリザルトが検索したものの場合は、ぼかし入り画像が保存済みの場合のみ、表示が可能です。

## ☆☆ ツイート

選択しているリザルトをツイートするブラウザページを開きます。

複数のリザルトを選択した状態で使うこともできます。

## ☆☆ フォルダを開く

リザルト画像が保存されているフォルダを開きます。

## ☆☆ フォルダを開く(ぼかし)

ライバル欄にぼかしの入ったリザルト画像が保存されているフォルダを開きます。

## ☆☆ フォルダを開く(グラフ)

グラフ画像が保存されているフォルダを開きます。

## ☆☆ 設定
設定ウィンドウを開きます。

## ☆☆ エクスポート

![エクスポート](https://user-images.githubusercontent.com/20245808/231683888-181a954f-ac71-4bf0-b0a9-274232c121c5.png)

メインウィンドウの「エクスポート」ボタンを押すと上のウィンドウが出ます。

この画面の「CSV出力」ボタンを押すとexportフォルダにいくつかのcsvファイルを作成します。

作成されたcsvファイルはMicrosoft ExcelやGoogle Spreadsheet(スプレッドシート)で開くことができます。

また、OBSを使用した録画・配信向けのサポート機能もあります。

[OBSに関わる使用方法について詳しくはこちら](https://github.com/kaktuswald/inf-notebook/wiki/Use-with-OBS)

## ☆☆ 誤認識を通報
画像の収集に協力する設定になっていると、ボタンを表示します。

リザルトの曲名が誤認識していたときにボタンを押してください。

## ☆☆ 各種オプション

画面左下の設定ボタンから設定を変更できます。

![setting](https://github.com/kaktuswald/inf-notebook/assets/20245808/d5b857a8-baff-4b27-9701-de45ec549932)

### ☆☆☆ 更新があるときのみリザルトを保存する
クリアタイプ・DJレベル・スコア・ミスカウントのいずれかにNEW RECORDがついているときのみ

リザルトを保存します。

### ☆☆☆ リザルトを記録したときに音を出す
リザルトを記録したときに音を出します。

### ☆☆☆ 自動で画像をファイルに保存する
リザルトが認識される度に自動的にファイル保存をします。

### ☆☆☆ 最近のリザルトに曲名を表示する
リザルトを認識した日時をリストに表示する代わりに、曲名を表示します。

曲名の認識ができなかった場合は「?????」と表示されます。

### ☆☆☆ 自動でライバルを隠した画像をファイルに保存する
リザルトが認識される度に自動的にライバルを隠してファイル保存をします。

### ☆☆☆ ファイル名の後尾に曲名をつける
保存する画像のファイル名の曲名の位置を日時の後ろにつけます。

### ☆☆☆ 最新の記録したリザルト画像を表示する
リザルトが認識されるたび、ウィンドウ上にリザルトを表示します。

### ☆☆☆ 画像の保存先のパス
画像ファイルの保存先を指定します。

### ☆☆☆ リザルト画像の収集
認識ミスが発生したときに画像を切り取ったものをクラウドにアップロードします。

アップロードされた画像は認識力の向上に使用されます。
