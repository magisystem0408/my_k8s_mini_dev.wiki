## k8sの実行について
基本、コンテナの実行ユーザーは、一般ユーザーで実行する方法は2つある。

- Dockerfile内でUSERで指定する。
- k8s-manifestsで、spec.containers.securityContext.runAsUserとspec.containers.securityContext.runAsNonRootで指定する