## built in controllerについて
build-in controllerはbuilt-in、deploy、rs、nsなどを管理している。

実際には、yamlをapi-serverに送り、そこからリソースを管理する、`controller-manager`に送る。
例えば、deploymentをapplyした時に、API-serverに送られ、そこから、`controller-manager`の、`deployment-controller`で管理される。


## kubernetes Operator
運用知識を埋め込んだソフトウェア
コントローラー+CRDのセット

## kunernetes Controller
- リソースの管理を制御ループを用いて行う、k8sのcomponent
- 実装コンポーネント
- 全てのcontrollerはOperatorであるとは限らない
