## カスタムチャート作成
`helm create <CHART NAME>`

## カスタムチャートインストール
`helm install <CHART NAME> ./path` --namespace <NAME SPACE>

## アップグレード
`helm upgrade nginx bitnami/nginx --dry-run`

`helm upgrade nginx bitnami/nginx -f overrides.yaml`

`helm rollback nginx RIVISION_NUMBER`


## その他
`helm list`
### インストールされたチャートからYAMLを取得
`helm get manifests nginx`

`helm get values nginx`

