## built in controllerについて
build-in controllerはbuilt-in、deploy、rs、nsなどを管理している。

実際には、yamlをapi-serverに送り、そこからリソースを管理する、`controller-manager`に送る。
例えば、deploymentをapplyした時に、API-serverに送られ、そこから、`controller-manager`の、`deployment-controller`で管理される。

## deploymentをapplyした時の挙動について
`k create deploy test --image=ngnix --replicas=1`をapplyした時、RESTで以下の様にapi-serverの方に変換されて、送られる。
`POST apis/apps/v1/namespace/default/deployments`
その後、api-serverは、`etcd`に作成されたinstanceが格納される。

で、`deploymentcontroller`は`api-server`の変更検知を監視している。



## kubernetes Operator
1. custom Resource
2. custom controller

を自分で作成してすることで、kubernetesのコアコンセプトに沿って、カスタムロジックを加えられる。

運用知識を埋め込んだソフトウェア
コントローラー+CRDのセット

## kunernetes Controller
- リソースの管理を制御ループを用いて行う、k8sのcomponent
- 実装コンポーネント
- 全てのcontrollerはOperatorであるとは限らない
