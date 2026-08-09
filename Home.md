# ☆ inf-notebook とは

beatmaniaIIDX INFINITASのリザルト画像を取得して、スコアなどを記録していくツールです。

***

**>> [inf-notebook-installer3.0.1.0.exe](https://github.com/kaktuswald/inf-notebook/releases/latest/download/inf-notebook-installer3.0.1.0.exe) <<**

**>> [最新リリース](https://github.com/kaktuswald/inf-notebook/releases/latest) <<**

***

# ☆ 更新内容(バージョン0.23.2.0)

## プレイ記録タブの使用オプション表示に「FLIP,A-SCR,LEGACY」の表示を追加

<img width="504" height="209" alt="image" src="https://github.com/user-attachments/assets/23f209d0-7d68-464f-b9e4-a9954e90fbd3" />

タイムスタンプとオプションの表示位置が入れ替わりました。

## リザルト詳細タブのオプション欄が正規だったときの表記を変更

<img width="343" height="187" alt="image" src="https://github.com/user-attachments/assets/456fea0d-e1de-4b61-990f-5ed32ecc04dd" />

正規のときは「--------」になります。プレイ記録タブの使用オプションと同じ表記に統一しました。

# ☆ 更新内容(バージョン0.23.1.1)

## 起動してもすぐ終了してしまう不具合の修正

## インストーラバージョン3.0.1.0のリリース
[inf-notebook-installer3.0.1.0.exe](https://github.com/kaktuswald/inf-notebook/releases/latest/download/inf-notebook-installer3.0.1.0.exe)
- インストールの完了で自動的に終了するチェックボックスを追加しました

<img width="578" height="313" alt="image" src="https://github.com/user-attachments/assets/d7691b01-d45a-4a80-a5cb-737a2bc9bec3" />

## 単体インストーラのリリース
ターゲットのバージョンをインストールする用のインストーラを新しく追加しました

[inf-notebook-v0.23.1.1-installer-standalone.exe](https://github.com/kaktuswald/inf-notebook/releases/download/v0.23.1.1/inf-notebook-v0.23.1.1-installer-standalone.exe) 
- 実行するとバージョン0.23.1.1がインストールされます

# ☆ 更新内容(バージョン0.23.0.0)

## 新しい画面キャプチャー方法を追加

画面キャプチャー方法に２つの方法が使用できます。

<img width="342" height="76" alt="image" src="https://github.com/user-attachments/assets/30186b2a-60da-49b1-9f57-99ae15e2f570" />

設定画面で変更ができます。

- DXGI Desktop Duplication

新実装のキャプチャー方法です。 **「最大化表示の最適化を無効」にしていてもキャプチャーできる場合があります。** この方法でキャプチャーに失敗する場合は、Windows APIを使用してください。

- Windows API

従来のキャプチャー方法です。デフォルト設定です。

## グラフの描画を調整
全ての記録に線を引くのではなく、自己ベスト記録の更新に線を引くようにしました。

<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/f65a9d43-3752-45b2-8bf5-7b16b1bf41ee" />

**旧グラフ**

<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/96f504d0-ca20-44f0-b81d-51089004a894" />

**新グラフ**

## アーケードのCSVをバージョン別にインポート

各バージョンのCSVをそれぞれインポートできます。アーケード記録のタブにて、記録を更新したバージョンと記録の推移を表示します。

<img width="398" height="258" alt="image" src="https://github.com/user-attachments/assets/fd9f7cbd-8043-4b4c-adbb-0280db71530d" />

**アーケード記録**

<img width="372" height="143" alt="image" src="https://github.com/user-attachments/assets/cc5eb560-a451-4b09-b0ad-dd0c6a019877" />

**インポート画面**

## 譜面プレイ記録のタブに、BPIを追加

[BPIM2](https://bpi2.poyashi.me/)(皆伝基準のスコア指標値)が対応している譜面のみ計算して表示します。(**ACにある譜面のレベル11・12**)

<img width="480" height="205" alt="image" src="https://github.com/user-attachments/assets/bd0ac469-5014-4fe9-82d5-f4f46db864c3" />

**譜面プレイ記録**

## DEEPER連携

譜面データのタブに、[DEEPER](https://deepers.site/)(DPのスコアトラッカー)の持つ譜面難易度や各種クリアレートを表示します。

<img width="384" height="289" alt="image" src="https://github.com/user-attachments/assets/ac4fb328-4ac1-4c5b-91f2-b1610e32f9b2" />

**譜面データ**

## exportフォルダの出力CSVに列を追加

ノーツ数とノーツレーダー属性の列を追加しました。

<img width="894" height="329" alt="image" src="https://github.com/user-attachments/assets/35f2cb26-b86f-4d02-9d0b-1a73cbc6edda" />

現状、データ不足で値がない譜面もあります。

## 報告・問い合わせフォームを追加

不具合報告・譜面データ修正要請・要望・質問など、連絡できます。

<img width="638" height="339" alt="image" src="https://github.com/user-attachments/assets/a2698e2e-66c0-4fe4-95a3-0f7b3a3b5501" />

最大10MBまでファイルを添付することができます。また、リザルト手帳の出力するログファイルを自動で添付します。

赤枠で囲んだ部分を追加しています。

## ウィンドウを閉じてから終了処理が完了するまでの間の表示メッセージを追加

<img width="346" height="147" alt="image" src="https://github.com/user-attachments/assets/84e2c943-818d-4769-8772-0713be024c95" />

## Special Thanksのボタンを追加

ボタンを押すと連携させていただいているページ・サイト等のリンクを表示します。

<img width="396" height="227" alt="image" src="https://github.com/user-attachments/assets/74c1fbdc-84e8-40c1-ba7c-a0edf403af5f" />

## 設定画面のGoogle連携の文言を変更

<img width="458" height="80" alt="image" src="https://github.com/user-attachments/assets/d71757e2-0926-480c-a184-1c359de496c9" />

## 起動時に「起動に失敗しました。」と表示される場合のある不具合を修正

起動・終了処理を大幅に見直しました。

## 譜面の記録などの表示がクリアされない不具合の修正

検索タブで存在しない譜面を選択した際の不具合です。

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
