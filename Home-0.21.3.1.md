# ☆ inf-notebook とは

beatmaniaIIDX INFINITASのリザルト画像を取得して、スコアなどを記録していくツールです。

***

**>> [inf-notebook-installer2.0.0.0.zip](https://github.com/kaktuswald/inf-notebook/releases/latest/download/inf-notebook-installer2.0.0.0.zip) <<**

**>> [最新リリース](https://github.com/kaktuswald/inf-notebook/releases/latest) <<**

***


# ☆ 更新内容(バージョン0.21.3.1)
## リザルト手帳起動時の最新バージョンの取得に失敗する不具合の修正

## 選曲画面の曲名認識に失敗したときに自動で画像をアップロードするときの条件を厳格化

## リソースデータが誤っていて存在しない曲名を認識したときに誤動作をする不具合の修正

## プレイ記録から更新の有り無しを判別するときの不具合を修正
リザルト手帳が強制終了する可能性があります

# ☆ 更新内容(バージョン0.21.2.0)
## 譜面記録にALL-SCR使用時の実績の表示を追加
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/dd0ec52a-6538-4848-9c85-e1cce0116a6c" />

## ウィンドウデザインCSSカスタマイズ対応
webフォルダ内にcustom.cssファイルを作成して記述すると、ウィンドウに反映されます。

## バグ修正
ベスト記録や実績がALL-SCRやREGUL-SPEEDオプション使用時の記録で更新してしまう可能性を修正しました。

これが原因で間違った記録が残っている場合、そのリザルト記録を手動で削除する必要があります。

## バージョン表記変更
4桁表記に戻りました。

# ☆ 更新内容(バージョン0.21.1)
## 新特殊オプションの「ALL-SCR」と「REGUL-SPEED」に対応
現在全てのオプションパターンを網羅しているわけではありませんが、順次対応を進めます。

## 最新バージョンの取得に失敗した際のメッセージ表示を追加

## 選曲画面の曲名認識失敗時に曲名の切り取り画像が自動的にアップロードする機能の追加
ゲームのアップデートによって選曲画面の曲名認識がすべてやり直しになったため、対応しやすいように追加しました。

今後少しずつ対応曲が増えていくことになります。

# ☆ 更新内容(バージョン0.21.0)

## レイアウトのカスタムが可能
<img width="593" height="356" alt="image" src="https://github.com/user-attachments/assets/1fd050e1-50f3-46f4-aa00-591c3af68022" />

デフォルト

<img width="768" height="412" alt="image" src="https://github.com/user-attachments/assets/2619abbd-3413-4d52-8430-06b73d381d33" />

カスタム例

<img width="738" height="73" alt="image" src="https://github.com/user-attachments/assets/da4e95da-87b9-4975-9efb-da16f6200aa7" />

ウィンドウサイズの固定をやめ、サイズ変更が可能になりました。全体化もできます。

もしレイアウトがおかしくなった場合はウィンドウ上部にある「レイアウトのリセット」ボタンを押してください。

## アーケードのCSVデータの読み込みを実装
<img width="457" height="369" alt="image" src="https://github.com/user-attachments/assets/2930d7fd-f006-4382-940c-fcb1b3eeea5e" />

1. アーケードのプレイデータCSVダウンロードのページを開きます(プレミアムコース加入が必要)。

2. クリップボードにコピーするかファイルに保存します。
- クリップボードにコピー1: 枠内のどこかを右クリックして「すべて選択」==>もう一度右クリックして「コピー」
- クリップボードにコピー2: 枠内のどこかをクリックして選択状態にして「Ctrl+A」==>「Ctrl+C」
- ファイルに保存: ダウンロードのボタンを押す

<img width="440" height="110" alt="image" src="https://github.com/user-attachments/assets/21d9d6fa-b150-4127-874d-69b4476fccab" />

3. コントロールタブの「アーケードのCSVをインポート」を押します。

<img width="511" height="105" alt="image" src="https://github.com/user-attachments/assets/518a73bd-3194-4865-b3d6-11562d879646" />

4. 「クリップボードから」か「ファイルを選択する」を押します。SPかDPかは、インポート時に内部で判別します。
- クリップボードにコピーしている場合は「クリップボードから」を押してください
- ダウンロードしている場合は「ファイルを選択する」を押してください

## タブの追加

### メモ
<img width="273" height="167" alt="image" src="https://github.com/user-attachments/assets/c8f93a58-9bf7-48b5-839a-7ddd89f231d9" />

譜面ごと(曲と難易度)にメモが書き残せます。

### アーケード記録
<img width="307" height="214" alt="image" src="https://github.com/user-attachments/assets/32504e77-667d-4f72-b912-86d09ea95b05" />

アーケードのCSVデータをインポートしておくと、譜面が選ばれたときにアーケードの記録を表示します。

### 譜面データ
<img width="314" height="215" alt="image" src="https://github.com/user-attachments/assets/54fdbdf3-6cfc-4aec-88b9-9db73089a2ea" />

選択している譜面の情報を表示するタブです。DP BATTLEのときはSPのデータを表示します。

## OBS連携機能の強化
<img width="742" height="182" alt="image" src="https://github.com/user-attachments/assets/1620c974-609f-44f5-8ea2-892076bd5787" />

OBSのソースに「ブラウザソース」でexport/recent_updates.htmlを追加すると最近プレイの更新記録をピックして表示できます。

<img width="360" height="205" alt="image" src="https://github.com/user-attachments/assets/a4b7b9a3-68b7-4169-9e81-b23b97d05731" />

OBSのソースに「ブラウザソース」でexport/score_results.htmlを追加すると選択譜面のベスト記録と過去のプレイデータが表示できます。

ブラウザソースを設定する際は「ローカルファイル」のチェックを入れて、参照から対象のファイルを選択してください。

## 各種リソースファイルのサイズを縮小
ファイルを圧縮しました。

起動時に行う最新リソースファイルのダウンロードが早くなります。

## クラウドからのファイルのダウンロードを高速化
ストレージサーバのリージョンを国内に変更しました。

## 使用オプション認識の調整
「BATTLE,S-RAN/S-RAN,FLIP」のような長いオプションの認識に失敗することがありました。

## 内部のWebSocket通信のフォーマットを調整
今後のOBS連携等の機能追加やりやすくなりました。

## exportフォルダで出力していたいくつかの画像ファイルを廃止
OBS連携用の機能でしたが、画像よりブラウザソースの方がHDD/SSDに優しいのでそちらを使ってください。
- 譜面記録: musicinformation.png ===> scoreinformatino.html
- 統計: summary.png ===> summary2.html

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
