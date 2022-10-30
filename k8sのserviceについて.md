## 自己証明書を作成して証明書をACMにUploadする

https://aws.amazon.com/jp/premiumsupport/knowledge-center/eks-kubernetes-dashboard-custom-path/


## application load balancerを使用したやり方

K8s上にaws-application-loabalancer-controller(namespace:kube-system)が作成されると、aws-application-loabalancer-controllerは、kube-apiを介して、Ingressリソースのイベント監視を行う。Ingressが作成されると、それを検知して、ALBを作成してくれる。Ingressが削除されると、ALBも削除される。

https://lab.mo-t.com/blog/k8s-update-load-balancer

<img width="733" alt="スクリーンショット 2022-10-30 13 09 32" src="https://user-images.githubusercontent.com/61937077/198862542-cf53f0ab-3d7d-4a18-bef5-88cce28095fd.png">


## nginx-ingress-controller

Serviceの組み合わせ

https://blog.recruit.co.jp/rmp/infrastructure/post-19310/


わかりやすいアーキテクチャ

https://docs.aws.amazon.com/ja_jp/prescriptive-guidance/latest/patterns/configure-mutual-tls-authentication-for-applications-running-on-amazon-eks.html



## istioのルーティングについての流れ
1. ingressgateway
2. gateway
3. virtual service
4. destination role
5. service