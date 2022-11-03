## podを作成するときはrunコマンドimageにイコールをつける。

`k run nginx --image=nginx`


## clusterで動いてるpodsのjsonpathを取得する方法

`k get pods -o jsonpath='{.items[*]}'`


## --dry-runをするときはclientをつける。

`k run nginx --image=nginx --dry-run=client -o yaml`