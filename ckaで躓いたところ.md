

    etcdはキーバリューストア
    kube-controller-managerはリソースの登録、操作
    kube-api-serverはリソースの管理
    kubeadmはclusterを作成してくれる。

## nodeを停止させるときに、前準備として、動作しているPodを別のNodeへ退避させるコマンドはk drain

### 基本、コンテナの実行ユーザーは、一般ユーザーで実行する方法は2つある。
- Dockerfile内でUSERで指定する。
- k8s-manifestsで、spec.containers.securityContext.runAsUserとspec.containers.securityContext.runAsNonRootで指定する


## podを作成するときはrunコマンドimageにイコールをつける。

`k run nginx --image=nginx`


## clusterで動いてるpodsのjsonpathを取得する方法

`k get pods -o jsonpath='{.items[*]}'`


## --dry-runをするときはclientをつける。

`k run nginx --image=nginx --dry-run=client -o yaml`


## pending状態がずっと続いている時は、schedulerがしっかり動いていない可能性が含まれる。
nodeフィールドが`none`になってる時、schedulerをよく見る必要がある。

→`-n kube-system`を見に行く必要がある。
`k get pod -n kube-system`


## taint/Tolerationについて
taint→PodをNodeへスケジューリングさせない機能。
`taint→node`に設定`tolerations→pod`でtaintとtolerationsの条件がマッチした時に、スケジューリングされるようになる。
https://qiita.com/Esfahan/items/843845bdbfefd8ea46d2

pod側で、どっちのnodeに振り分けられるかについては、taintについて着目する必要がある。

taintを作成するとき、
`k taint node <NODE-NAME> <key>=<value>:<EFFECT>`
<EFFECT>には、NoScheduleなどが入る。

また、taintを外したいとき、末尾にマイナスをつけてあげると、削除される。
`k taint node <NODE-NAME> <ここにtaintの内容>-`

## yamlを書き換えたら、replaceコマンドが有効である。
`k replace --force -f nginx.yaml`

## headerを出さない。
`k get pod --no-headers`

## `wc`コマンドについて
- `-l`：入力ファイルの文字数を標準出力に出力します。

http://itdoc.hitachi.co.jp/manuals/3021/3021313320/JPAS0343.HTM


## update戦略について
- imageをupdateする時
`k set image deploy/<DEPLOYMENT> nginx=nginx:1.3.1`
- rollbackさせるとき
`k rollout undo deploy/<DEPOLYMENT>`

- recreateとrollingupdateの違い

Recreate：古いレプリカセットを全部消して作り直す。
RollingUpdate：一つづつ置き換えていく。


## kubeconfigについて
- clusterの情報
- contextsの情報
- userの情報



