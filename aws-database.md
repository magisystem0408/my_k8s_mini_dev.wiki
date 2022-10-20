## AWS Glueのメイン機能は2つ

データレイクとデータウェアハウスの中間位置にいる。

- Glueのテーブル(AWS Glue Data Catalog)
よく言われるデータカタログのこと、データのスキーマ情報を持っている。
データベース毎に管理する。

- Glueのジョブ(AWS Glue ETL)
ETL処理の実行基盤
3種類から選択可能(python shell,spark,spark streaming)


## 事例
Iotからjsonなどで送られてきたデータをRedshiftなんかに入れたい。
だが、項目名やデータの型などの分析基盤側で扱いづらい状態にある時、いい感じにしてくれる

https://www.youtube.com/watch?v=Hj8bhs0evns&t=403s
![スクリーンショット 2022-10-20 22 37 11](https://user-images.githubusercontent.com/61937077/196963801-4660a052-16be-4355-b660-dbfdca02a752.png)

- E
保存されている生データを取得
- T
カラム名・データ型を変換
- L
分析基盤へロードする。


