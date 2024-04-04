# ☆ inf-notebook とは

beatmaniaIIDX INFINITASのリザルト画像を取得して、スコアなどを記録していくツールです。

**-------------------------------------**

**>> [inf-notebook-v0.16.0.0.zip](https://github.com/kaktuswald/inf-notebook/releases/download/v0.16.0.0/inf-notebook-v0.16.0.0.zip) <<**

**-------------------------------------**

# ☆ 更新内容(バージョン0.16.0.0)

* マルチモニタ使用環境の場合に動作しない可能性のある不具合の修正

* いくつかのアナウンス表示を追加

<img src="https://github.com/kaktuswald/inf-notebook/assets/20245808/0aa05d0f-a8a8-450a-a696-e804b6eab334" width="30%" />
<img src="https://github.com/kaktuswald/inf-notebook/assets/20245808/30cb8a32-38da-4c65-9f67-f21ddd74222b" width="30%" />
<img src="https://github.com/kaktuswald/inf-notebook/assets/20245808/35173468-7b4e-42a2-b235-7bf0199c0f7d" width="30%" />

* プレイ中更新があったときや選曲画面の自己ベスト取込で統計データ画像もリアルタイムで更新する

![image](https://github.com/kaktuswald/inf-notebook/assets/20245808/ce73102f-b099-414f-a0b8-b84847f71fe2)
⇒
![image](https://github.com/kaktuswald/inf-notebook/assets/20245808/c5d52729-051c-4184-9373-7312038dd44d)

inf-notebook/export/summary.pngが更新されます。リザルト手帳画面上では表示しませんが、Alt+F9(デフォルトの場合)で表示します。

* 設定ウィンドウやポップアップウィンドウがなるべくメインウィンドウの上に重なるように表示

![image](https://github.com/kaktuswald/inf-notebook/assets/20245808/e787c026-522f-4be0-acec-fc89f9ebe470)

必ずメインウィンドウの中央に表示されるとは限りません。

* ホットキーが効かなくなる不具合が改善するかもしれません

![image](https://github.com/kaktuswald/inf-notebook/assets/20245808/b2d94b52-6ce9-4986-a599-8ce36aa1ed8e)

INFINITASをアクティブにしているときのみ有効です(リザルト手帳上に「スクショ可能」と出ているとき)。

特に統計データ表示(Alt+F9)はINFINITASアクティブ外でも使いたくなるかもしれないのでご留意ください。

# ☆ スクリーンショット
<!--
![main1](https://github.com/kaktuswald/inf-notebook/assets/20245808/14a93951-b61d-485e-a122-f83d2dbfd346)
![main2](https://github.com/kaktuswald/inf-notebook/assets/20245808/e2b5df54-84c6-4bd8-a34b-b55169f83ca9)
![main3](https://github.com/kaktuswald/inf-notebook/assets/20245808/db4581af-a873-4287-8095-4d2a116ee711)
![統計](https://github.com/kaktuswald/inf-notebook/assets/20245808/43c164f0-f744-438f-98a6-102094e1260b)
![曲情報half](https://github.com/kaktuswald/inf-notebook/assets/20245808/3d790a52-12e3-44f3-a205-c46a7dc6e21f)
-->

<img src="https://github.com/kaktuswald/inf-notebook/assets/20245808/14a93951-b61d-485e-a122-f83d2dbfd346" width="30%" />
<img src="https://github.com/kaktuswald/inf-notebook/assets/20245808/e2b5df54-84c6-4bd8-a34b-b55169f83ca9" width="30%" />
<img src="https://github.com/kaktuswald/inf-notebook/assets/20245808/db4581af-a873-4287-8095-4d2a116ee711" width="30%" />


<img src="https://github.com/kaktuswald/inf-notebook/assets/20245808/43c164f0-f744-438f-98a6-102094e1260b" width="30%" />
<img src="https://github.com/kaktuswald/inf-notebook/assets/20245808/3d790a52-12e3-44f3-a205-c46a7dc6e21f" width="30%" />

# ☆ インストール
***
**>> [inf-notebook-v0.16.0.0.zip](https://github.com/kaktuswald/inf-notebook/releases/download/v0.16.0.0/inf-notebook-v0.16.0.0.zip) <<**

zipファイルをダウンロードして、解凍してください。

解凍ファイルの中のinf-notebook.exeをダブルクリックして、起動してください。

**バージョンアップの際は解凍ファイルを全て上書きしてください。**

***

[リリース一覧](https://github.com/kaktuswald/inf-notebook/releases)

Wikiの編集が忘れられている場合は、リリース一覧から最新バージョンを見つけてください・・。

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
***

リザルトをすぐ閉じずに、**0.5秒くらいは表示させ**続けてください。

**ミッション**や**ビット獲得**のカットインが表示された場合は、表示が**消えてから**0.5秒程度の表示が必要です。

「今日のリザルト」タブのリストから選択するとリザルトを表示します。

保存したいリザルトを選択してボタンを押すと画像ファイルを保存します。

フォルダを開くボタンを押すと、表示している画像が保存されているフォルダを開きます。

![ツイート](https://user-images.githubusercontent.com/20245808/221154776-9b71dd81-8154-4163-be96-4ad1a7cc980f.png)

ツイートボタンを押すとブラウザでTwitterページを開きます。

![複数選択](https://user-images.githubusercontent.com/20245808/221152657-3b6480b0-8710-4d86-8cb5-083e82f071c5.png)

CtrlキーやShiftキーを使って複数のリザルトを選択して、ツイートすることもできます。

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

