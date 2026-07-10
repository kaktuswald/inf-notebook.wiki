# ☆ inf-notebook とは

beatmaniaIIDX INFINITASのリザルト画像を取得して、スコアなどを記録していくツールです。

***

**>> [inf-notebook-installer2.0.0.0.zip](https://github.com/kaktuswald/inf-notebook/releases/latest/download/inf-notebook-installer2.0.0.0.zip) <<**

**>> [最新リリース](https://github.com/kaktuswald/inf-notebook/releases/latest) <<**

***

# ☆ 更新内容(バージョン0.22.2.0)
## ブラウザにFirefoxを使用している場合に正常に起動しない不具合の修正

# ☆ 更新内容(バージョン0.22.1.0)
## 起動してもすぐに落ちてしまう不具合の修正

## 取得した最新バージョン番号の表示を追加
<img width="319" height="117" alt="image" src="https://github.com/user-attachments/assets/e6c21001-531c-4067-81b4-f589ebf6800b" />

# ☆ 更新内容(バージョン0.22.0.0)
## Rootage・HEROIC VERSEのリザルトに対応

## 出力CSVファイルのGoogleドライブアップロード機能の追加
- 機能を有効にするには、設定画面で認証を行う必要があります
- 認証済みで設定をONにしていれば、リザルト手帳終了時にGoogleドライブにCSVファイルをアップロードします
- 初回のみ、Googleドライブ上にinf-notebookというフォルダを作り、新規のCSVファイルが作成されます
- 二回目以降は同ファイルを上書き更新します
- 認証情報の削除やアップロード済みのファイルを削除したりゴミ箱に移動すると、次回アップロードではまた新規にフォルダとファイルが作成されます
<img width="408" height="87" alt="image" src="https://github.com/user-attachments/assets/92906b30-824c-410f-9e42-52488cb21609" />
<img width="308" height="144" alt="image" src="https://github.com/user-attachments/assets/1cb00ce5-35e3-48ed-b2a0-21dc50995c3d" />

## スマートフォン等の別デバイスからメモを編集できる機能の追加
<img width="552" height="125" alt="image" src="https://github.com/user-attachments/assets/6b6f5ead-d96e-4f4d-8790-5c858c39de36" />

- メモのタブに表示されるQRコードをデバイスのカメラで読み取り、ページを開いてください
- デバイスがリザルト手帳起動PCと同一のネットワークに接続されている必要があります

## 自分の名前にフィルターを適用しない設定を追加
<img width="563" height="187" alt="image" src="https://github.com/user-attachments/assets/910b5a8f-8838-43fd-88da-ebfc918ce1bb" />
<img width="320" height="180" alt="image" src="https://github.com/user-attachments/assets/a67d5430-1f0c-4755-b4e8-0cb1d2fc9c92" />

## リザルトのレーダーの認識を実装
- 画像の赤枠の部分を認識します
- この画像認識を使用して、ノーツレーダーデータを収集する場合があります
<img width="271" height="465" alt="image" src="https://github.com/user-attachments/assets/9a94f90e-232a-4222-9ea7-27e9a0363965" />

- ノーツレーダー表示のときはライバル欄のぼかし処理が誤って入らないようになりました
<img width="320" height="180" alt="image" src="https://github.com/user-attachments/assets/4d719d26-9413-490a-8f91-0f8639863081" />

## リザルト詳細のタブにALL-SCR,REGUL-SPEED使用表示を追加
<img width="415" height="200" alt="image" src="https://github.com/user-attachments/assets/d21f3fc0-10a6-4c22-aa6b-776cc81db9aa" />
<img width="437" height="203" alt="image" src="https://github.com/user-attachments/assets/b4d9b586-753e-49c2-bf9c-403159e82725" />

## 譜面データのタブに非公式難易度の表示を追加
- 現在は、SP非公式難易度表・ereter.net・DBR難易度表に対応しております
- 将来的に表示内容が増える可能性があります
<img width="368" height="241" alt="image" src="https://github.com/user-attachments/assets/57b23f0b-f413-4340-8d93-786827947fa0" />

## レーダー詳細タブの表示にレートを追加
<img width="369" height="280" alt="image" src="https://github.com/user-attachments/assets/c32caab0-a5b3-4d14-8eb3-c1374f6836d0" />

## 譜面データタブにその譜面のノーツレーダーの表示を追加
<img width="423" height="241" alt="image" src="https://github.com/user-attachments/assets/f627118b-429b-40c1-a038-8660c400a728" />

## 出力CSVに列を追加
- ALL-SCR使用時の実績・クリアタイプ・DJレベルの列を追加しました
<img width="212" height="226" alt="image" src="https://github.com/user-attachments/assets/2469d33a-1d80-45fc-a6af-02990153ac54" />

## ノーツレーダー順位のCSV出力に列を追加
- その譜面のMAX値と現在のスコアのレートを追加しました
<img width="342" height="121" alt="image" src="https://github.com/user-attachments/assets/368dff1a-3c1a-4a5c-b43e-2161ae33509a" />

## ノーツレーダー計算の誤差の修正

## 統計のポストのボタンが使用できない不具合の修正
<img width="497" height="307" alt="image" src="https://github.com/user-attachments/assets/d6aa2314-883e-4e87-abd4-5c1d1af70418" />

## グラフにH-RAN,ALL-SCR,REGUL-SPEEDを使用したリザルトが反映される不具合の修正
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/bce588a3-5db8-41e7-b6f7-ef4295d7193d" />

## エクスポートウィンドウを開いたときにエラーが出る場合のある不具合を修正

# ☆ インストール
***
**>> [inf-notebook-installer2.0.0.0.zip](https://github.com/kaktuswald/inf-notebook/releases/latest/download/inf-notebook-installer2.0.0.0.zip) <<**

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

<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/d44f5aab-3cfc-4966-8909-009b9e186565" />

***
リザルトをすぐ閉じずに、**0.5秒くらいは表示させ**続けてください。

**ビット獲得**のカットインが表示された場合は、表示が**消えてから**0.5秒程度の表示が必要です。

## ☆☆ メインウィンドウ
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/ceaf3e18-6de1-4490-b1f8-6a33ee50a485" />

### ☆☆☆ 左上の表示
- 【INFINITASを見つけました】リザルト手帳がINFINITASを見つけていると黄色文字で表示します。
- 【スクリーンショット可能】INFINITASをアクティブにしているときにスクリーンショットが撮れます。手動で撮る場合はホットキーが使用できます。デフォルトだとAlt+F10です。

### ☆☆☆ 中央(やや左)のタブ
メインのタブです。
リザルト画像など、各種タブに色々表示します。

### ☆☆☆ 左下のボタン
- 【設定】リザルト手帳の設定を変更します。
- 【エクスポート】exportフォルダに出力するファイルの説明や一部ファイルの操作、デザインの設定変更をします。
- 【CSV出力】exportフォルダにいくつかのCSVファイルを出力します。
- 【最近のデータのリセット】exportフォルダ内recent.htmlの内容をリセットします。

### ☆☆☆ 右上のタブ
- 【最近のリザルト】選択したリザルトを表示したり操作します。
- 【曲検索】曲を検索して、記録を確認したりプレイ履歴を見たりします。
- 【イベント】バトルや大会イベント関連のタブです。イベントの参加や登録をします。
- 【レーダー】ノーツレーダー値の順位を見ます。

### ☆☆☆ 右下の記録表示
- 【曲名】現在選択している譜面の曲名が出ます。
- 【プレイ回数】選択している譜面を今までにプレイした回数が出ます。
- 【ベスト】選択している譜面のベスト記録と、記録した日時や使用オプションが出ます。
- 【履歴】選択したリザルトの記録が出ます。

## ☆☆ メインタブの詳細

### ☆☆☆ インフォメーション
起動時の状態やインフィニタスがローディングになったときに表示します。

<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/906e5c7f-581d-4f62-a241-99673f62e740" />
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/fc42efbc-0d54-4f8a-9d2d-05f8fec9b4fa" />
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/49c30062-3e0e-4b2d-a892-2e5742cbd6ad" />

### ☆☆☆ 統計
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/7cda833c-8ca9-42d3-8bb1-57336ecfb534" />

- 【カウント方式 切替】設定の「統計データの曲数」を切り替えて再集計します。
- 【表示内容 設定】設定ウィンドウの統計タブを開きます
- 【統計のポスト】統計データをポストするページを開きます。
- 【エクスポートフォルダを開く】(ノーツレーダータブのボタンと同一機能)統計画像(summary.png)の保存先のフォルダを開きます。

### ☆☆☆ ノーツレーダー
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/bf15b1ef-db7c-4c22-9cac-93cc914ecfdf" />

- 【ノーツレーダーのポスト】ノーツレーダーデータをポストするページを開きます。
- 【エクスポートフォルダを開く】(統計タブのボタンと同一機能)ノーツレーダー画像(notesradar.png)の保存先のフォルダを開きます。

### ☆☆☆ スクリーンショット
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/0eadb532-c209-4d28-a379-89dd00458160" />

- 【リザルトフォルダを開く】リザルト画像の保存先のフォルダを開きます。前バージョンからボタンの場所が移動しています。
- 【ライバル隠しフォルダを開く】ライバル欄をぼかしたリザルト画像の保存先のフォルダを開きます。前バージョンからボタンの場所が移動しています。
- 【ライバル隠し 切替】表示リザルト画像のライバル欄のぼかしの有無を切り替えます。

### ☆☆☆ 譜面記録
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/e32c96c8-50c9-4953-89cf-8aa032738834" />

- 【画像保存】表示している画像を保存します。
- 【譜面記録のポスト】(グラフタブのボタンと同一機能)表示している譜面の記録をポストするページを開きます。
- 【フォルダを開く】譜面記録画像の保存先のフォルダを開きます。

### ☆☆☆ グラフ
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/04eb1a7a-25b8-4510-a749-2a18bd6d5baf" />

- 【画像保存】表示している画像を保存します。
- 【譜面記録のポスト】(グラフタブのボタンと同一機能)表示している譜面の記録をポストするページを開きます。
- 【フォルダを開く】グラフ画像の保存先のフォルダを開きます。

## ☆☆ 右上のタブ

### ☆☆☆ 最近のリザルト
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/76417355-9004-44a6-b642-17c9a0994f22" />

選択したリザルトをメインのスクリーンショットタブに表示します。

リザルトを選択すると各種ボタンが押せます。リザルトはCtrlやShiftを押しながらで複数選択できます。

- 【画像保存】リザルトを画像ファイル保存します。
- 【ライバル隠して保存】ライバル欄にぼかしを入れてリザルト画像をファイルに保存します。
- 【ポスト】Xにポストします。
- 【誤認識の通報】(設定の【画像の収集に協力する】が有効時)リザルト画像の切り抜きをクラウドにアップロードします。

### ☆☆☆ 曲検索タブ
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/8d9401f8-5d08-4069-91fd-9134cd1afd4f" />

バージョンと曲名を入力して該当する曲名を検索できます。

プレイモード・譜面難易度・曲名を選択すると、メインの譜面記録タブに記録データを表示します。

更に右下のリストからタイムスタンプを選択することで、そのときのリザルトを表示します。

- 【選択曲の記録全削除】選択している曲の記録をすべて削除します。選択曲のすべての譜面が対応になるのでお気をつけください。
- 【選択譜面の記録全削除】選択している譜面の記録をすべて削除します。
- 【選択記録の削除】選択しているタイムスタンプの記録を削除します。

削除ボタンを押して記録を消してもファイルに保存した画像は残りますが、リザルト手帳からは表示できなくなります。

現在バージョンでは削除しても統計データとノーツレーダーの再計算は行いません。

### ☆☆☆ イベントタブ
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/48628571-fcc7-4359-86d3-ae985d56aac1" />

イベントへ参加すると、イベント開催者に自動的にリザルトが投稿される機能です。

- 【バトル】期間中のリザルトがすべて投稿されます。
- 【スコア大会】対象曲のリザルトが投稿されます。参加してからの初回プレイ時と、以降スコアが更新されたときに投稿されます。
- 【ミスカウント大会】対象曲のリザルトが投稿されます。参加してからの初回プレイ時と、以降ミスカウントが更新されたときに投稿されます。

【イベント登録】のボタンからイベントの作成ができます。
公開設定で登録すれば、すべてのリザルト手帳ユーザが簡単に参加が可能です。

### ☆☆☆ ノーツレーダータブ
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/801ff056-f998-43fa-a19d-0060815d9c13" />

プレイモードを選択するとノーツレーダー値を表示します(TOTAL)。

更に特性を選択するとその特性のレーダー値と譜面ごとの順位を表示します。

- 【対象10位】平均値計算の対象になる10譜面を表示します。
- 【上位50曲】同じ曲の難易度違いを含めた、全譜面対象のレーダー値上位50譜面を表示します。

## ☆☆ 設定
<img width="246" height="148" alt="image" src="https://github.com/user-attachments/assets/fb4af2c0-2321-4d79-b4c3-ca8e4b1276bc" />
<img width="246" height="148" alt="image" src="https://github.com/user-attachments/assets/1b4a6ad6-6462-4fe7-ab9b-d7dfe4230ec8" />

設定ウィンドウを開きます。

### ☆☆☆ 一般
- 【更新があるときのみリザルトを記録する】クリアタイプ・DJレベル・スコア・ミスカウントのいずれかが更新されているときのみリザルトを記録します。
- 【記録した時などに音を出す】リザルトを記録したときやスクリーンショットを撮った時などに音を鳴らします。
- 【自動で画像をファイルに保存する】リザルトを記録したときにリザルト画像を自動でファイル保存します。
- 【自動でライバルを隠した画像をファイルに保存する】リザルトを記録したときにライバルを隠した画像を自動でファイル保存します。
- 【ライバルのフィルターを最小限にする】フィルター範囲をライバルのDJネームのみに絞ります。
- 【ファイル名の後尾に曲名をつける】保存ファイルのファイル名につける曲名を、タイムスタンプの後ろにつけます。
- 【スクリーンショット】スクリーンショットを撮るためのショートカットキーです。
- 【選曲画面のアップロード】選曲画面の曲名認識用の切り取り画像をクラウドにアップロードするためのショートカットキーです。
- 【統計データの曲数】対象の譜面数のみをカウントするか、達成している譜面数をすべてカウントするかを選択します。
- 【最新の記録したリザルト画像を表示する】新しく記録したリザルトを自動で選択して表示します。
- 【常にライバルを隠したリザルト画像を表示する】表示されるリザルト画像のライバル欄を常にぼかし状態にします。
- 【画像の保存先のパス】保存する画像ファイルの保存先を設定します。
- 【起動時の表示画像】リザルト手帳を起動して初期処理が終わった後に表示する画像を選択します。
- 【Xのポストに付するハッシュタグ】Xにポストするときに自動でつけるハッシュタグをカスタムします。
- 【画像の収集に協力する】リザルトで曲名等が認識できなかった場合に切り取り画像を自動でクラウドにアップロードします。
- 【ポート メインサーバ】内部で実行するHTTPサーバのポート番号です。
- 【ポート ソケットサーバ】内部で実行するWebSocketサーバのポート番号です。

### ☆☆☆ 統計
メインの統計タブに表示する集計対象を選択します。

## ☆☆ エクスポート
<img width="246" height="148" alt="image" src="https://github.com/user-attachments/assets/51f835cf-5088-474c-876c-9126e67fac9b" />
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/128e2253-df33-48f3-9e9d-ae7cebb85d05" />
<img width="246" height="148" alt="image" src="https://github.com/user-attachments/assets/949e7d4a-9dbd-414a-880b-bd4b50e9491a" />
<img width="246" height="148" alt="image" src="https://github.com/user-attachments/assets/d223f829-9c40-4722-bf15-02f99381c995" />
<img width="246" height="148" alt="image" src="https://github.com/user-attachments/assets/5aa68ca7-f41b-4233-9059-fb74fd912498" />

メインウィンドウの「エクスポート」ボタンを押すと上のウィンドウが出ます。

この画面の「CSV出力」ボタンを押すとexportフォルダにいくつかのcsvファイルを作成します。

作成されたcsvファイルはMicrosoft ExcelやGoogle Spreadsheet(スプレッドシート)で開くことができます。

また、OBSを使用した録画・配信向けのサポートをします。

[OBSに関わる使用方法について詳しくはこちら](https://github.com/kaktuswald/inf-notebook/wiki/Use-with-OBS)
