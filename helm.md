## アップグレード
`helm upgrade nginx bitnami/nginx --dry-run`

`helm upgrade nginx bitnami/nginx -f overrides.yaml`

- ロールバック
`helm rollback nginx RIVISION_NUMBER`