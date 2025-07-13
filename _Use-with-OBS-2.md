# OBSでの連携

<img width="986" height="593" alt="image" src="https://github.com/user-attachments/assets/e5802b31-650f-4370-afa7-d199828d9304" />

<img width="986" height="593" alt="image" src="https://github.com/user-attachments/assets/c6ede169-e303-4b1c-992d-90668627b0d3" />

<img width="986" height="593" alt="image" src="https://github.com/user-attachments/assets/bc49fabf-377d-4111-9fc7-6b4f6779bf01" />

リザルト手帳で出力するファイルをOBSに利用することができます。

# ブラウザソースで使用できるファイル(1) v0.19.0.0以降

- summary2.html
- notesradar.html
- scoreinformation.html
- scoregraph.html
- screenshot.html
- information.html

## 使用方法
OBSで「ブラウザ」ソースを追加してください。

![ソースの追加](https://user-images.githubusercontent.com/20245808/231675618-f862c0e7-c871-4070-8dcc-1d946e4066fd.png)

追加したソースのプロパティを開いて、「ローカルファイル」のチェックを入れて、目的のファイルを指定してください。

![プロパティ](https://user-images.githubusercontent.com/20245808/236614330-8f3984ff-1f0c-40c9-82e7-0aabe3173c62.png)

> [!TIP]
> OBSとリザルト手帳(インフィニタス)を実行しているPCが異なる場合は、exportフォルダ内にあるsetting.cssを編集してください。
> 
> <img width="770" height="363" alt="image" src="https://github.com/user-attachments/assets/30258e0a-6631-46ba-bd4d-0e852bc69a65" />
> 
> <img width="278" height="99" alt="image" src="https://github.com/user-attachments/assets/975cd7f9-7c0f-46c3-b82f-8ecba8b0fff1" /> => <img width="278" height="99" alt="image" src="https://github.com/user-attachments/assets/f0265c39-5a68-4ae1-bad8-b65324dce963" />
> 
> リザルト手帳を実行しているPCのLAN内IPアドレスが「192.158.1.57」ならこのようにします。
>
> ポート番号(例:8763)はリザルト手帳の設定画面で確認できます。

### summary2.html
<img width="1280" height="720" alt="9e6129cd-78bd-4b2d-b2be-5658a84d983b" src="https://github.com/user-attachments/assets/ad232f1a-3712-48c3-9dc9-92785404aa1d" />

統計データを表示します。

### notesradar.html
<img width="1280" height="720" alt="f4a179b3-95ea-42d8-b813-464a7978f84d" src="https://github.com/user-attachments/assets/91b52eb0-d180-49cb-9384-35bc539bb9e5" />

ノーツレーダーを表示します。

### scoreinformation.html
<img width="1280" height="720" alt="7072ee22-52f9-421d-8855-23f6cfd67b88" src="https://github.com/user-attachments/assets/36607bfa-d80d-4709-9c02-7893dff41129" />

選択している譜面の記録を表示します。自己ベストのスコアやミスカウントと記録したときの配置オプションなどが見られます。

### scoregraph.html
<img width="1280" height="720" alt="d639b147-cf92-4c3e-bb80-a3f224246ab6" src="https://github.com/user-attachments/assets/2510d360-d09e-453b-a473-7e307a87f7ef" />

選択している譜面のグラフを表示します。スコアやミスカウントの遷移が確認できます。

### screenshot.html
<img width="1280" height="720" alt="download" src="https://github.com/user-attachments/assets/2b791bbe-5ba4-456b-96ba-2a7dd307770e" />

リザルト手帳のスクリーンショットタブに表示されているリザルト画像を表示します。

### information.html
<img width="1280" height="720" alt="7eb236aa-c7aa-4048-8b2c-8ac3d2752c1c" src="https://github.com/user-attachments/assets/016d8a0d-23dc-43ed-bd1a-df61a47be2cf" />

リソース更新中や、インフィニタスがローディング中など、各種リザルト手帳の状態を表示します。

# ブラウザソースで使用できるファイル(2)

- recent.html
- summary.html

## 使用方法
OBSで「ブラウザ」ソースを追加してください。

![ソースの追加](https://user-images.githubusercontent.com/20245808/231675618-f862c0e7-c871-4070-8dcc-1d946e4066fd.png)

追加したソースのプロパティを開いて、「ローカルファイル」のチェックを入れて、目的のファイルを指定してください。

![プロパティ](https://user-images.githubusercontent.com/20245808/236614330-8f3984ff-1f0c-40c9-82e7-0aabe3173c62.png)

カスタムCSSを使うこともできます。

![プロパティ2](https://user-images.githubusercontent.com/20245808/236614334-4a8502b2-31b9-47a0-a168-9914f28097e8.png)

## recent.html

recent.htmlでは過去12時間のプレイ曲数とプレイした曲が表示できます。

ただし途中落ちして更新もしなかったリザルトは対象としません。

![recenthtml](https://github.com/kaktuswald/inf-notebook/assets/20245808/240e356a-cefd-43f4-91cf-1ff892c8ec0c)

ブラウザソースのデフォルトのサイズは800x600なので、必要に応じて高さを変更してください。

高さを大きくすることで曲名をたくさん表示できるようになります。

プレイ曲数とプレイ曲目を違う場所に配置したい場合は、recent.htmlを表示するソースを複数作成してクロップ(トリミング)等してください。

<img width="986" height="593" alt="image" src="https://github.com/user-attachments/assets/2e78e4ad-18ea-463e-ab46-acade0426799" />

カスタムCSSでスコアの合計やクリアの回数を表示することもできます。

## summary.html

summary.htmlでは統計データを表示できます。

![Screenshot 2023-05-06 17-37-43](https://user-images.githubusercontent.com/20245808/236613337-5f4f8118-8d00-4815-978b-d31e93862211.png)

出したいものを変更する場合はエクスポートウィンドウで表示したいものを選択して、作成されたCSSをブラウザソースのカスタムCSSにコピー＆ペーストしてください。

<img width="986" height="593" alt="image" src="https://github.com/user-attachments/assets/68228a70-279f-43f9-875b-833aa15af4bb" />
