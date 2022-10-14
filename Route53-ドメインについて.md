## TTL(Time to Live)
DNSのキャッシュ期間

## CNAMEとAliasについて
ロードバランサーとCloudFrontはAWSのホスト名を公開している。
`hoge.elb.amazonaws.com`に`myhoge.domain.com`でアクセスできるようにしたい時にいずれかで使用する。

### CNAME
非ルートドメインを使用できる。`something.domain.com`など

### Alias
非ルートドメインとルートドメインを使用できる
`domain.com`でも動作する。

<img width="468" alt="スクリーンショット 2022-10-14 23 55 11" src="https://user-images.githubusercontent.com/61937077/195877744-175daf6e-5d4e-4610-9c4e-7cb37a87b26b.png">

### 再起問い合わせ
自らがネームサーバーを辿る際に使う問い合わせ
### 反復問い合わせ
問い合わせ先に反復問い合わせを依頼する。


### DNSサーバーについて
#### ネームサーバー

