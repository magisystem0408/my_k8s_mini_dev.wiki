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
