# Bootstrap 目录说明

本目录下的资源**不会被 Argo CD 自动同步**，必须手动 apply。

## 首次部署
kubectl apply -f root.yaml

## 修改 root.yaml 后
必须手动执行上面的命令，git push 不会触发更新。

## 灾难恢复
集群重建后，只需执行本目录下的 root.yaml，
其余所有应用会由 root 自动拉起。
