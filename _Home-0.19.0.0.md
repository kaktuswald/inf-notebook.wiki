# ☆ inf-notebook とは

beatmaniaIIDX INFINITASのリザルト画像を取得して、スコアなどを記録していくツールです。

***

**>> [inf-notebook-installer1.0.0.0.zip](https://github.com/kaktuswald/inf-notebook/releases/latest/download/inf-notebook-installer1.0.0.0.zip) <<**

**>> [最新リリース](https://github.com/kaktuswald/inf-notebook/releases/latest) <<**

***

# ☆ 更新内容(バージョン0.19.0.0)

## 画面デザインを大幅に変更
![image](https://github.com/user-attachments/assets/e620526b-4476-4532-bfe4-8ed888bef93d)
- OBSの画面キャプチャーを使用する場合、Windows10 (1903以降)を選択する必要があります。

![image](https://github.com/user-attachments/assets/eb3793f3-4b94-4ac2-8ce1-3c4439bed408)

## メインタブの背景色を切り替えるボタンを追加
- これは試験的な実装です、白背景で見難かったら切り替えてください。

![image](https://github.com/user-attachments/assets/1cbfbdee-90fc-4939-a334-4c0a80e710d8)
![image](https://github.com/user-attachments/assets/b3e6dee6-3d0a-4b02-bfa7-795372603db1)

## 各種画像のデザインを大幅に変更
![image](https://github.com/user-attachments/assets/72a72140-313d-4319-a524-5eded50478a8)
![image](https://github.com/user-attachments/assets/5f62d9c3-d2a1-47aa-be78-18da719a4a42)
![image](https://github.com/user-attachments/assets/c9b930d6-b547-404f-9b87-119d57f87797)
![image](https://github.com/user-attachments/assets/231c60f4-9d6e-4f71-9b19-a91ea2584995)

## 最近のリザルトのリストに今日の記録かどうかの表示を追加
- 正確には、現在起動中に記録されたものかどうかです。このチェックが入っている記録でないと、リザルト画像のファイル保存ができません。

![image](https://github.com/user-attachments/assets/41c477a4-8d42-4dc6-8004-75b7a2518872)

## OBSにブラウザソースとして使用できるファイルを追加
統計・ノーツレーダーや、選択している譜面の記録やグラフをOBSに載せることができます。
exportフォルダ内の「summary2.html」・「notesradar.html」や「scoreinformation.html」・「scoregraph.html」を追加してください。
OBSを実行するPCがリザルト手帳を実行するPCと異なる場合は、「setting.css」ファイルを編集してリザルト手帳を実行しているPCのIPアドレスを指定してください。

また、メインタブの「インフォメーション」(information.html)と「スクリーンショット」(screenshot.html)の画像もOBSに追加できます。

> [!TIP]
> 以前からある「summary.png」「musicinformation.png」「notesradar.png」はいくつかの理由から将来的に機能を消すつもりです。
>
> 使用されている方は、今回追加の方式に切り替えてもらえると助かります。こちらのほうが応答が早いです。

![image](https://github.com/user-attachments/assets/c8890ff4-5fc1-4dc4-974c-068a634a5deb)

## 譜面が選択されたときに、グラフが表示されるように変更
- 前までは、グラフの表示に画面クリックが必要でした。

## 画面上から各種の画像がドラッグ＆ドロップできるように変更
- インフォメーション・統計・ノーツレーダー・スクリーンショット(リザルト)・譜面記録・グラフのすべての画像がドラッグ＆ドロップできます。
- ファイルへの保存に使えます。
- ポストに画像をつけやすくなりました。

## 「連携投稿」を「イベント」に変更
- イベントの運用方法はこれまで通り、[Discord](https://discord.com/)との連携です。
- イベントがリザルト手帳上で登録できるようになりました。
- 登録の際の項目に「期限」が追加されました。
- 公開設定で登録されたイベントは、リザルト手帳上で容易にイベント参加ができます。
- 非公開設定の場合は、登録時に発行されるIDの入力でイベント参加します。
- ライバル欄のぼかし設定はイベントごとではなく、プレイヤー名と同様の共通設定としました。

> [!TIP]
> Discord連携とは、リザルトが自動でDiscordの指定のテキストチャンネルに投稿される仕組みのことです。
>
> ウェブフックの作り方は[こちらの記事【GameWith】](https://gamewith.jp/discord/458325)をご参照ください。
>
> 順序としては、ウェブフックを作成してからイベント登録を行います。

![image](https://github.com/user-attachments/assets/7b353446-1b4e-4d1e-9e7e-3ad5e8b5b464)
![image](https://github.com/user-attachments/assets/8f03acb3-a54c-432a-a4c3-5dd7fccc5e8f)
![image](https://github.com/user-attachments/assets/0332e875-4301-4395-90ce-061e39446adf)

## 常にライバルを隠した画像を表示する設定を追加
<img width="343" height="103" alt="image" src="https://github.com/user-attachments/assets/523bdd13-d2bd-4640-85a6-acad2d84d840" />

- スクリーンショットのタブ内でボタンで切り替えることもできます。

<img width="217" height="54" alt="image" src="https://github.com/user-attachments/assets/680e842a-cc03-4e13-95d4-fbef18179a7a" />

## 「選択譜面の記録全削除」ボタンを追加
![image](https://github.com/user-attachments/assets/303f7425-d398-49c2-ae39-0376289db46b)

## ノーツレーダーのポスト時のテキストフォーマットを変更
![image](https://github.com/user-attachments/assets/72fb9665-756d-4d12-add8-f1704d2f66e6)
===>
![image](https://github.com/user-attachments/assets/8c171919-d031-46da-8bae-f75331e49e13)

## 「最近のリザルト」タブ内のリストの曲名・タイムスタンプ表示の切り替えを廃止
- リストには常に曲名を表示します。
- 「最近のリザルトに曲名を表示する」の設定項目を削除しました。

## 設定項目の追加
![image](https://github.com/user-attachments/assets/a1bcc1bb-1ce0-486b-8fc2-09a78cb9baa2)

- メインサーバ

バックグラウンドでHTTPサーバが動作します。そのポート番号です。
副次的な利用方法を将来的に実装するかもしれません。

- ソケットサーバ

バックグラウンドでSocketサーバが動作します。そのポート番号です。
将来的な機能拡張用に試験運用中です。

> [!TIP]
> 設定された番号が使用できない場合、適当に別のポート番号が使用されます。
> 決まったポート番号を使用したい場合は変更してください。

## 初回起動時の、収集画像アップロードのお願いのメッセージを削除

## メニューを削除
- ウィンドウデザインを変更したために使用できなくなりました。
- その代わりにメニューから実行できていた「CSV出力」と「最近のデータのリセット」のボタンを追加しました。

![image](https://github.com/user-attachments/assets/1858293a-bcc7-4837-a60e-a8f2dde10f3f)

# ☆ インストール
***
**>> [inf-notebook-installer1.0.0.0.zip](https://github.com/kaktuswald/inf-notebook/releases/latest/download/inf-notebook1.0.0.0.zip) <<**

圧縮ファイルを解凍して、infnotebook_installer.exeを実行してください。

![image](https://github.com/kaktuswald/inf-notebook/assets/20245808/eb96996a-1d8b-4834-bb53-1d49dc2a8e56)

インストール先を選択することができます。アップデートの際は、インストールされているフォルダを選択してください。

もしくは以下のリンクから圧縮ファイルをダウンロードして解凍してください。

**>> [最新リリース](https://github.com/kaktuswald/inf-notebook/releases/latest) <<**

***
# ☆ 初回起動時の注意
***
初回起動時に以下のような確認ウィンドウが出ますが、許可してください。
***
![image](https://github.com/user-attachments/assets/c214ed8a-1fcf-4389-b560-cc66e1b1bb29)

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

> [!TIP]
> **この設定はチェックの外れた状態が初期設定です。**

# ☆ 使い方
inf-notebookを起動した状態で、INFINITASをプレイしてください。

***
INFINITASが起動直後のローディング中・選曲画面・リザルト画面のときに

inf-notebookはINFINITASを見つけることができます。

inf-notebookがINFINITASを見つけると、「INFINITASを見つけました」とウィンドウに表示します。

<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/4ba3de86-2536-4526-97c7-59d08b1ea1f8">

***
リザルトをすぐ閉じずに、**0.5秒くらいは表示させ**続けてください。

**ビット獲得**のカットインが表示された場合は、表示が**消えてから**0.5秒程度の表示が必要です。

## ☆☆ メインウィンドウ
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/2c078ec0-1b9d-440d-b6ec-fb7d8fa63a3c">

### ☆☆☆ 左上の表示
- 【INFINITASを見つけました】リザルト手帳がINFINITASを見つけていると黄色文字で表示します。
- 【スクショ可能】INFINITASをアクティブにしているときにスクリーンショットが撮れます。手動で撮る場合はホットキーが使用できます。デフォルトだとAlt+F10です。

### ☆☆☆ 中央(やや左)のタブ
メインのタブです。
リザルト画像など、各種タブに色々表示します。

### ☆☆☆ 左下のボタン
- 【設定】リザルト手帳の設定を変更します。
- 【エクスポート】exportフォルダに出力するファイルの説明や一部ファイルの操作、デザインの設定変更をします。

### ☆☆☆ 右上のタブ
- 【最近のリザルト】選択したリザルトを表示したり操作します。
- 【曲検索】曲を検索して、記録を確認したりプレイ履歴を見たりします。
- 【連携投稿】リザルトをDiscordサーバに投稿する設定をします。
- 【レーダー】ノーツレーダー値の順位を見ます。

### ☆☆☆ 右下の記録表示
- 【プレイ回数】選択している譜面を今までにプレイした回数が出ます。
- 【ベスト】選択している譜面のベスト記録と、記録した日時や使用オプションが出ます。
- 【履歴】選択したリザルトの記録が出ます。

## ☆☆ メインタブの詳細

### ☆☆☆ インフォメーション
起動時の状態やインフィニタスがローディングになったときに表示します。

<img width="187" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/e7c8a6a3-a735-4542-b3bd-6fd5193ddd11">
<img width="187" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/71051cbd-6a11-4a57-9fb6-312c1c8b2c97">
<img width="187" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/4bfcea64-e278-456e-a666-4cf43b32f28d">
<img width="187" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/3b619b00-5c1c-4277-8bd2-ff06b4e8f712">

### ☆☆☆ 統計
<img width="372" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/6d503bf2-5e47-4584-8d91-0b454ba92fd9">

- 【カウント方式 切替】設定の「統計データの曲数」を切り替えて再集計します。
- 【表示内容 設定】設定ウィンドウの統計タブを開きます
- 【統計のポスト】統計データをポストするページを開きます。
- 【エクスポートフォルダを開く】(ノーツレーダータブのボタンと同一機能)統計画像(summary.png)の保存先のフォルダを開きます。

### ☆☆☆ ノーツレーダー
<img width="372" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/c04bb01e-8cc7-4bce-815f-633dcbe26149">

- 【ノーツレーダーのポスト】ノーツレーダーデータをポストするページを開きます。
- 【エクスポートフォルダを開く】(統計タブのボタンと同一機能)ノーツレーダー画像(notesradar.png)の保存先のフォルダを開きます。

### ☆☆☆ スクリーンショット
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/ee3e5d77-b96f-4a46-aec9-6983f0c0b4a4">

- 【リザルトフォルダを開く】リザルト画像の保存先のフォルダを開きます。前バージョンからボタンの場所が移動しています。
- 【ライバル隠しフォルダを開く】ライバル欄をぼかしたリザルト画像の保存先のフォルダを開きます。前バージョンからボタンの場所が移動しています。

### ☆☆☆ 譜面記録
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/8aca90db-a39a-4407-9fb4-979c476ef198">

- 【画像保存】表示している画像を保存します。
- 【譜面記録のポスト】(グラフタブのボタンと同一機能)表示している譜面の記録をポストするページを開きます。
- 【フォルダを開く】譜面記録画像の保存先のフォルダを開きます。

### ☆☆☆ グラフ
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/1da0c801-4444-49d8-84a4-754796ec4265">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/48fd263a-f5c3-4b39-a2d2-365e45660dbb">

【未作成】と出ているときは、文字あたりをクリックするとグラフ画像を作ります。

- 【画像保存】表示している画像を保存します。
- 【譜面記録のポスト】(グラフタブのボタンと同一機能)表示している譜面の記録をポストするページを開きます。
- 【フォルダを開く】グラフ画像の保存先のフォルダを開きます。

## ☆☆ 右上のタブ

### ☆☆☆ 最近のリザルト
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/cfb80964-d034-4dfe-88de-aaa906494ed7">

選択したリザルトをメインのスクリーンショットタブに表示します。

リザルトを選択すると各種ボタンが押せます。リザルトはCtrlやShiftを押しながらで複数選択できます。

- 【画像保存】リザルトを画像ファイル保存します。
- 【ライバル隠して保存】ライバル欄にぼかしを入れてリザルト画像をファイルに保存します。
- 【ポスト】Xにポストします。
- 【誤認識の通報】(設定の【画像の収集に協力する】が有効時)リザルト画像の切り抜きをクラウドにアップロードします。

### ☆☆☆ 曲検索タブ
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/999041a7-3401-405d-895f-1920a5c15427">

バージョンと曲名を入力して該当する曲名を検索できます。

プレイモード・譜面難易度・曲名を選択すると、メインの譜面記録タブに記録データを表示します。

更に右下のリストからタイムスタンプを選択することで、そのときのリザルトを表示します。

- 【選択曲の記録全削除】選択している曲の記録をすべて削除します。選択曲のすべての譜面が対応になるのでお気をつけください。
- 【選択記録の削除】選択しているタイムスタンプの記録を削除します。

削除ボタンを押して記録を消しても画像は残りますが、リザルト手帳からは表示できなくなります。

現在バージョンでは削除しても統計データとノーツレーダーの再計算は行いません。

### ☆☆☆ 連携登録タブ
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/40fe46d7-5f01-49a5-9440-5fb84a62283a">

投稿先を設定しておくことで、Discordというサービスの設定先のテキストチャンネルに自動的にリザルトが投稿される機能です。

大会等のスコア集計作業のサポート目的の機能です。

投稿機能の使い方やDiscordサーバ管理者の方の設定方法は以下のリンクから見てください。

***
[連携投稿の設定方法](https://github.com/kaktuswald/inf-notebook/wiki/%E9%80%A3%E6%90%BA%E6%8A%95%E7%A8%BF)

[連携投稿(サーバ設定)](https://github.com/kaktuswald/inf-notebook/wiki/%E9%80%A3%E6%90%BA%E6%8A%95%E7%A8%BF(%E3%82%B5%E3%83%BC%E3%83%90%E8%A8%AD%E5%AE%9A))
***

### ☆☆☆ ノーツレーダータブ
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/5aae1945-8553-4450-953e-f0498c9c9a12">

プレイモードを選択するとノーツレーダー値を表示します(TOTAL)。

更に特性を選択するとその特性のレーダー値と譜面ごとの順位を表示します。

- 【対象10位】平均値計算の対象になる10譜面を表示します。
- 【上位50曲】同じ曲の難易度違いを含めた、全譜面対象のレーダー値上位50譜面を表示します。

## ☆☆ 設定
<img width="255" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/b1d57599-1f6a-4cdb-a7dd-b72c3b580039">
<img width="255" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/b6d984d3-3663-420f-bbe2-3ae176c2805e">
<img width="255" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/65cd947d-530f-4ab4-9e87-814111c6d486">

設定ウィンドウを開きます。

### ☆☆☆ 一般
- 【更新があるときのみリザルトを記録する】クリアタイプ・DJレベル・スコア・ミスカウントのいずれかが更新されているときのみリザルトを記録します。
- 【記録した時などに音を出す】リザルトを記録したときやスクリーンショットを撮った時などに音を鳴らします。
- 【最近のリザルトに曲名を表示する】最近のリザルトのリストに曲名を表示します。オフの場合はタイムスタンプを表示します。
- 【自動で画像をファイルに保存する】リザルトを記録したときにリザルト画像を自動でファイル保存します。
- 【自動でライバルを隠した画像をファイルに保存する】リザルトを記録したときにライバルを隠した画像を自動でファイル保存します。
- 【ライバルのフィルターを最小限にする】フィルター範囲をライバルのDJネームのみに絞ります。
- 【ファイル名の後尾に曲名をつける】保存ファイルのファイル名につける曲名を、タイムスタンプの後ろにつけます。
- 【スクリーンショット】スクリーンショットを撮るためのショートカットキーです。
- 【選曲画面のアップロード】選曲画面の曲名認識用の切り取り画像をクラウドにアップロードするためのショートカットキーです。
- 【統計データの曲数】対象の譜面数のみをカウントするか、達成している譜面数をすべてカウントするかを選択します。
- 【最新の記録したリザルト画像を表示する】新しく記録したリザルトを自動で選択して表示します。
- 【画像の保存先のパス】保存する画像ファイルの保存先を設定します。
- 【起動時の表示画像】リザルト手帳を起動して初期処理が終わった後に表示する画像を選択します。
- 【画像の収集に協力する】リザルトで曲名等が認識できなかった場合に切り取り画像を自動でクラウドにアップロードします。

### ☆☆☆ 統計
メインの統計タブに表示する集計対象を選択します。

## ☆☆ エクスポート
<img width="406" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/c2e1686e-5d00-42f5-9789-d5fa7978fec2">
<img width="406" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/74dcd916-65bd-41ee-99cf-efe2c2177242">
<img width="406" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/8b9abeb2-d131-40e6-8e7c-129fb6fb347f">
<img width="406" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/21ba7335-10b3-4b0e-8966-65e0aeebe6b9">

メインウィンドウの「エクスポート」ボタンを押すと上のウィンドウが出ます。

この画面の「CSV出力」ボタンを押すとexportフォルダにいくつかのcsvファイルを作成します。

作成されたcsvファイルはMicrosoft ExcelやGoogle Spreadsheet(スプレッドシート)で開くことができます。

また、OBSを使用した録画・配信向けのサポートをします。

[OBSに関わる使用方法について詳しくはこちら](https://github.com/kaktuswald/inf-notebook/wiki/Use-with-OBS)
