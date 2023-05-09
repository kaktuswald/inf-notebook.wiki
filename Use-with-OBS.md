# OBSでの連携

リザルト手帳で出力するファイルをOBSに利用することができます。

![OBSについて](https://user-images.githubusercontent.com/20245808/231674496-c977a8a7-eb41-4316-9a4d-0f8e238a095a.png)

OBSで「ブラウザ」ソースを追加してください。

![ソースの追加](https://user-images.githubusercontent.com/20245808/231675618-f862c0e7-c871-4070-8dcc-1d946e4066fd.png)

追加したソースのプロパティを開いて、「ローカルファイル」のチェックを入れて、目的のファイルを指定してください。

![プロパティ](https://user-images.githubusercontent.com/20245808/236614330-8f3984ff-1f0c-40c9-82e7-0aabe3173c62.png)

カスタムCSSを使うこともできます。

![プロパティ2](https://user-images.githubusercontent.com/20245808/236614334-4a8502b2-31b9-47a0-a168-9914f28097e8.png)

# recent.html

recent.htmlでは過去12時間のプレイ曲数とプレイした曲が表示できます。

ただし途中落ちして更新もしなかったリザルトは対象としません。

![Screenshot 2023-05-06 17-55-34](https://user-images.githubusercontent.com/20245808/236614123-4616026d-e593-4ea4-9350-56f0379a4674.png)

ブラウザソースのデフォルトのサイズは800x600なので、必要に応じて高さを変更してください。

高さを大きくすることで曲名をたくさん表示できるようになります。

プレイ曲数とプレイ曲目を違う場所に配置したい場合は、recent.htmlを表示するソースを複数作成してクロップ(トリミング)等してください。

![recent](https://user-images.githubusercontent.com/20245808/237033188-22ad2813-2d6a-4c5f-8e22-2cad130f44b6.png)

カスタムCSSでスコアの合計やクリアの回数を表示することもできます。

# summary.html

summary.htmlでは統計データを表示できます。

![Screenshot 2023-05-06 17-37-43](https://user-images.githubusercontent.com/20245808/236613337-5f4f8118-8d00-4815-978b-d31e93862211.png)

出したいものを変更する場合はエクスポートウィンドウで表示したいものを選択して、作成されたCSSをブラウザソースのカスタムCSSにコピー＆ペーストしてください。

![summary](https://user-images.githubusercontent.com/20245808/236613008-a483c2d2-a8e7-4faf-b424-b74caefc169d.png)

