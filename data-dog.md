## datadog-agentのcomponent
- `Collector`：15sec毎にメトリクスを収集してチェックする。
- `Forwarder`：ペイロードをHTTPSでDataDogに送る

## 注意点
DataDog Agentはデフォルトでは利用可能な全てのコンテナを自動検出する。
コスト削減のために
- `isitio proxy`コンテナ
- `kube-system`内の`coredns,efs-csi-node、kube-proxy、metrics-server`といったアプリケーションとは無関係なコンテナからログ収集を避けたい

### コンテナを除外するには以下のようなEnvsを設定する。
- DD_CONTAINER_EXCLUDE
- DD_CONTAINER_EXCLUDE_METRICS
- DD_CONTAINER_EXCLUDE_LOGS

上記の`Envs`に対して、`Key-Value`ペアで指定する。(datadog.envに指定する)
- name:
- image:
- kube_namespace: