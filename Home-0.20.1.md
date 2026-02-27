# ☆ inf-notebook とは

beatmaniaIIDX INFINITASのリザルト画像を取得して、スコアなどを記録していくツールです。

***

**>> [inf-notebook-installer1.0.0.0.zip](https://github.com/kaktuswald/inf-notebook/releases/latest/download/inf-notebook-installer1.0.0.0.zip) <<**

**>> [最新リリース](https://github.com/kaktuswald/inf-notebook/releases/latest) <<**

***

# ☆ 更新内容(バージョン0.20.1)

## イベントモードの調整
- 等倍速以外のプレイ時にも記録が送信されていた不具合を修正
- 投稿されたリザルトのテキストに日時を追加
- イベントのステータス「予告」「開催中」「終了」の表示を追加
- イベント開催期間終了後にすぐリストから消えるのではなく、１週間は残るように変更
- 登録時の削除コードの入力を追加、登録したイベントの削除ができるように変更
- 登録時にローカルに保存されるファイルのファイル名と内容を調整
- 参加者がイベントの参加を辞退した場合に開催者に通知するように変更
- バトルモードイベントは「開始日時」「終了日時」を編集できなくし、登録日時から必ず８時間で終了するように変更
- イベント開催期間の最大日数を63日に変更
- 起動時のイベントのお知らせに、「イベントが始まりました」のメッセージを追加、開催期間中の初回起動時に一度だけ表示する
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/8e384332-9a32-40df-939e-1a58d3172721" />
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/08af849e-7d7d-49be-a70d-e623553089d7" />

## リソースファイルとイベント情報の取得が長引いたり失敗した場合に正常に動作しなくなる不具合の修正
- クラウドストレージへのアクセスを非同期化

## 内部のWebSocket通信のフォーマットの調整
- 画像データを返すためだけの構造を調整し、多用途に使用できるようにjsonに変更

## exportフォルダ内のいくつかのhtmlファイルの修正
- インデントにタブとスペースが混在していた
- いくつかのファイルのタイトルが誤っていた

# ☆ 更新内容(バージョン0.20.0)

## プレイ速度の変更オプションに対応
- プレイ速度を変更した記録には、その表示が挿入されます。
- プレイ速度の変更された記録は、グラフには反映されません。
<img width="404" height="295" alt="image" src="https://github.com/user-attachments/assets/b1b39ecb-eb0b-4899-b1a3-229de67b5c11" />
<img width="525" height="200" alt="image" src="https://github.com/user-attachments/assets/72a3129f-c8a1-4e39-beb9-1277956a384b" />

## 「DP BATTLE」のプレイモードを追加
<img width="320" height="180" alt="31ec6b41-9e59-44bf-8205-b6700d7840b5" src="https://github.com/user-attachments/assets/86d2d721-07c0-45b6-81a2-fe0c35095914" />
<img width="320" height="180" alt="b05e1d4e-3239-46bc-b033-50d492a51da9" src="https://github.com/user-attachments/assets/d026793b-0123-4087-a396-d38d51698d8b" />
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/c08c1259-1df7-4197-b328-bf2b9d588b86" />

- SPともDPとも区別してリザルトを記録します。
- exportフォルダにはDP BATTLEのCSVファイルを新しく出力します。

> [!TIP]
> DP BATTLEを区別するために、今後はリザルト画面のグラフ表示が「グルーヴゲージ」になっているときのみ記録します。
> 「レーンごとの精度」や「小節ごとの精度」表示の場合は記録しなくなるので、お気をつけください。

## CSV出力ファイルのフォーマットを変更
- 正規配置での記録とS-RANDOM配置での記録の列を追加しました。
- クリアタイプ・DJレベル・スコア・ミスカウントごとの更新したときの配置オプションの列を追加しました。

<img width="725" height="159" alt="image" src="https://github.com/user-attachments/assets/d58fb72f-19d3-4dff-803d-4498f0fd9468" />
<img width="547" height="159" alt="image" src="https://github.com/user-attachments/assets/8f9a865e-03af-432d-9d33-5c2cca1ab69a" />

## 設定した画像でライバル欄を隠す機能を実装
- pngファイルの透過は適用されます。
- 位置調整や画像の拡大率の設定が可能です。
- 画像次第でライバル欄のすべてが隠れない場合がありますので十分留意してください。
<img width="640" height="360" alt="1" src="https://github.com/user-attachments/assets/070e4265-7f89-465e-b282-39c5a61d1999" />
<img width="493" height="296" alt="2" src="https://github.com/user-attachments/assets/801f4771-a0de-4c9d-bd64-6c03191a65ef" />

## イベント機能の調整
- 開催イベント登録時の入力欄に「開催者」「コメント」「サイトURL」「公開開始日時」を追加
- 「公開開始日時」はその日時になるまで、イベント閲覧のリストに出ませんし、起動時の通知にも出ません。
- イベント開催者に送信される参加者のリザルト画像にぼかし加工を入れる設定を削除し、加工されなくしました。
- その代わりリザルト画像には特殊な加工が入ります。
- 起動時に参加イベントが終了している場合、その旨をウィンドウで通知します。
- イベントのリストにマウスカーソルを合わせるとイベントの詳細が確認できます。
- イベント閲覧ウィンドウを開いたときにプレイヤー名設定が「NO NAME」や設定なしの場合はプレイヤー名入力を促します。

<img width="493" height="296" alt="1" src="https://github.com/user-attachments/assets/399e55e2-4f2b-481b-a9b5-1c540595a6dd" />
<img width="493" height="296" alt="2" src="https://github.com/user-attachments/assets/10790c66-692c-4136-b169-ba6a36303cbe" />
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/d49e2886-04d4-4837-90c5-d8ac4a3738ff" />
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/1c334510-2ce2-449e-be05-3a18f9118da5" />
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/9eb790dd-c083-486a-a1ab-e15258b19cdb" />
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/db3136fa-6afc-4a1f-97e3-fc4e49cab56e" />
<img width="640" height="360" alt="1" src="https://github.com/user-attachments/assets/a6e5b322-b1e4-40dc-aef3-25cb4c20ca11" />

## 最新リソースファイルをダウンロード中に強制終了した場合に次回以降正常に起動しなくなる不具合を修正
- 起動直後、バックグラウンドで処理する最新リソースのダウンロードが中断されると、次回以降の起動でエラーが出るようになっていました。

## ノーツレーダーのリストの微調整
- 各譜面の最大値の表示を追加しました。
- スコアが0点の譜面は表示しません。
- ヘッダのテキストを微調整しました。

<img width="317" height="169" alt="image" src="https://github.com/user-attachments/assets/f737b8b4-1ef7-4e16-bb15-ee402461120a" />

## 曲名に付随するプレイモードと譜面難易度の表示を曲名の頭に移動
- 曲名が長いと省略されて見えなくなってしまうためです。

<img width="319" height="137" alt="image" src="https://github.com/user-attachments/assets/75a141e7-5ba0-4c8c-ba33-a52229e8af34" />

## メインタブ選択切替のショートカットキーを追加
- S・D・F・H・J・K・Z・X・C・V・B・N・M・<はゲームの鍵盤にアサインされているキーなので使用はお勧めしません。
- Shiftはゲームのスクラッチにアサインされているキーなので使用はお勧めしません。

<img width="263" height="195" alt="image" src="https://github.com/user-attachments/assets/1f9255fe-4f26-4aba-a9f4-349aee7fb381" />

## 長いオプションにも対応
- これまで「BATTLE,S-RAN/S-RAN,FLIP」のようにオプションが長くなっていた場合は正常に取り込めていませんでした。

<img width="138" height="238" alt="dc2df29c-7f14-11f0-9363-c8044db6323d" src="https://github.com/user-attachments/assets/383edd1b-735e-4635-99bd-515107e6e3d2" />

## 「誤認識の通報」ボタン機能の修正
- 機能しておりませんでした。

## 画像保存先フォルダの選択ボタンを実装
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/314350fa-306b-40f5-b859-d91c513739f5" />

## 譜面記録の配置オプションごとの記録に新要素を追加
- F-COMBOとAAAの **同時** を記録している場合は「F-COMBO & AAA」という表示をします。
- MAXを記録している場合は「MAX」という表示をします。
- 追加した表示は、譜面難易度と同じ影色がつきます。

<img width="555" height="97" alt="image" src="https://github.com/user-attachments/assets/f54940a4-d302-4839-be15-62bb36c136eb" />
<img width="543" height="91" alt="image" src="https://github.com/user-attachments/assets/bb00e190-8e85-4631-a978-ac4d910cde73" />

## OBS連携用のHTMLファイルの調整
- 記録のない譜面を選択したときは前の選択をクリアして「画像なし」を表示します。
- DP BATTLE(DPでBATTLEオプションを入れている)のときはDP BATTLEの記録を表示します。

## ゲームのローディング画面認識の調整
- 表示が「ローディング中」の状態から戻るときに、メインタブを前に表示していたタブに戻るように変更
- プレイ中に誤って「ローディング中」になってしまう不具合を修正

## キャプチャー不可のときのエラーメッセージを追加
- ゲーム画面をキャプチャーしても真っ黒画像がずっと続く場合はエラーメッセージを表示します。
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/e04b8e5e-fd3e-43b2-a7bc-2092d282a7d8" />

> [!TIP]
> ゲーム実行ファイルの「全画面表示の最適化を無効にする」が有効になっている場合の対策として盛り込みました。

## 起動時に画像ファイルの保存先フォルダの有無を確認
- 画像ファイルの保存先フォルダが存在しない場合はエラーメッセージを表示します。
<img width="493" height="296" alt="image" src="https://github.com/user-attachments/assets/e574f868-89af-4324-924b-40d97483d22e" />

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
