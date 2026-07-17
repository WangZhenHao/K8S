kubectl exec -it [pod-name] -- /bin/bash
kubectl logs [pod-name]
kubectl get pods
kubectl apply -f [file-name]
kubectl delete -f [file-name]
kubectl describe pod [pod-name]
kubectl describe service [service-name]
kubectl get pods -o wide

kubectl get namespaces

三个部分配置

1）metadate


2) specification

<!-- 自动生成 -->
3）status



etcd holds the current state of the any k8s component.




案例：

kubectl apply -f mongo-secret.yaml
kubectl apply -f mongo-deployment.yaml

kubectl get secret

解决依赖装不上问题：
## 2. 在宿主机拉取官方 MongoDB 镜像
docker pull mongo:latest

## 3. 将镜像加载到 Minikube
minikube image load mongo:latest


minikube service mongo-express-service



# namespace

kubectl create namespace [my-name]



# ingress

kubectl get ns
<!-- 安装ingress -->
minikube addons enable ingress

<!-- 看ingress-nginx-controller -->
kubectl get pod -n kube-system


kubectl get all -n kubernetes-dashboard

kubectl get ingress -n kubernetes-dashboard

kubectl describe ingress -n kubernetes-dashboard




# pv and pvc

pv: admin provisions storage resource

pvc: user creates claim to pv