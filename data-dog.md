## 注意点
DataDog Agentはデフォルトでは利用可能な全てのコンテナを自動検出する。
コスト削減のために
- `isitio proxy`コンテナ
- `kube-system`内の`coredns,efs-csi-node、kube-proxy、metrics-server`といったアプリケーションとは無関係なコンテナからログ収集を避けたい