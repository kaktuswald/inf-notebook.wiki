# ☆ inf-notebook とは

beatmaniaIIDX INFINITASのリザルト画像を取得して、スコアなどを記録していくツールです。

***

**>> [inf-notebook-installer1.0.0.0.zip](https://github.com/kaktuswald/inf-notebook/releases/latest/download/inf-notebook-installer1.0.0.0.zip) <<**

**>> [最新リリース](https://github.com/kaktuswald/inf-notebook/releases/latest) <<**

***

# ☆ 更新内容(バージョン0.18.2.0)

- EPOLISのリザルト背景に対応

- Xにポストする際に付するハッシュタグの設定を追加

![image](https://github.com/user-attachments/assets/803e43a4-76eb-4fa4-ab70-b6ed177cb40a)

ハッシュタグに限らず活用することもできます。

# ☆ 更新内容(バージョン0.18.1.0)

## プレイ中にINFINITASがローディング中だと誤認識する不具合の修正

## リザルトの曲名認識の微調整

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
<img width="372" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/6d503bf2-5e47-4584-8d91-0b454ba92fd9">

- 【カウント方式 切替】設定の「統計データの曲数」を切り替えて再集計します。
- 【表示内容 設定】設定ウィンドウの統計タブを開きます
- 【統計のポスト】統計データをポストするページを開きます。
- 【エクスポートフォルダを開く】(ノーツレーダータブのボタンと同一機能)統計画像(summary.png)の保存先のフォルダを開きます。

### ノーツレーダー
<img width="372" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/c04bb01e-8cc7-4bce-815f-633dcbe26149">

- 【ノーツレーダーのポスト】ノーツレーダーデータをポストするページを開きます。
- 【エクスポートフォルダを開く】(統計タブのボタンと同一機能)ノーツレーダー画像(notesradar.png)の保存先のフォルダを開きます。

### スクリーンショット
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/ee3e5d77-b96f-4a46-aec9-6983f0c0b4a4">

- 【リザルトフォルダを開く】リザルト画像の保存先のフォルダを開きます。前バージョンからボタンの場所が移動しています。
- 【ライバル隠しフォルダを開く】ライバル欄をぼかしたリザルト画像の保存先のフォルダを開きます。前バージョンからボタンの場所が移動しています。

### 譜面記録
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/8aca90db-a39a-4407-9fb4-979c476ef198">

- 【画像保存】表示している画像を保存します。
- 【譜面記録のポスト】(グラフタブのボタンと同一機能)表示している譜面の記録をポストするページを開きます。
- 【フォルダを開く】譜面記録画像の保存先のフォルダを開きます。

### グラフ
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/1da0c801-4444-49d8-84a4-754796ec4265">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/48fd263a-f5c3-4b39-a2d2-365e45660dbb">

【未作成】と出ているときは、文字あたりをクリックするとグラフ画像を作ります。

- 【画像保存】表示している画像を保存します。
- 【譜面記録のポスト】(グラフタブのボタンと同一機能)表示している譜面の記録をポストするページを開きます。
- 【フォルダを開く】グラフ画像の保存先のフォルダを開きます。

## リザルト関連のボタンの移動
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/6ed13a42-f7ef-4847-93ed-79dc86f3a359">

いくつかのボタンの場所を移動しました。

最近のリザルトタブから対象のリザルトを選択して、ボタンを押してください。リザルトはCtrlやShiftを押しながらで複数選択できます。

- 【画像保存】リザルトを画像ファイル保存します。
- 【ライバル隠して保存】ライバル欄にぼかしを入れてリザルト画像をファイルに保存します。
- 【ポスト】Xにポストします。
- 【誤認識の通報】(設定の【画像の収集に協力する】が有効時)リザルト画像の切り抜きをクラウドにアップロードします。

## 曲検索タブ内のボタンの追加
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/6719cae8-485d-4386-9c7e-e77f5b11755e">

前バージョンまで右クリックメニューでできた処理をボタンにしました。

- 【選択曲の記録全削除】選択している曲の記録をすべて削除します。選択曲のすべての譜面が対応になるのでお気をつけください。
- 【選択記録の削除】選択しているタイムスタンプの記録を削除します。

削除ボタンを押して記録を消しても画像は残りますが、リザルト手帳からは表示できなくなります。

現在バージョンでは削除しても統計データとノーツレーダーの再計算は行いません。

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
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/22573936-6086-47d5-8121-4e7e395ae8a9">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/cb262012-f06a-4134-97f0-248076e859d5">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/e6766666-d06e-41ee-990c-09f7c429dea5">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/78997503-ad49-4f99-984f-3c88e9e22f5e">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/9b72c901-3e8f-4b10-85c8-b5198404d926">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/0a1b4c41-5dc0-4deb-8c27-0b4475749029">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/ff5527ba-6eab-4ac8-b3cc-9cabec1f849c">
<img width="373" alt="image" src="https://github.com/kaktuswald/inf-notebook/assets/20245808/738c8b46-d5be-4b50-b1db-aca81b7d1961">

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
