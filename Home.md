Welcome to the googlecontainer wiki!

docker pull docker.io/mirrorgooglecontainers/kube-apiserver-amd64:v1.14.3
docker tag docker.io/mirrorgooglecontainers/kube-apiserver-amd64:v1.14.3 k8s.gcr.io/kube-apiserver-amd64:v1.14.3

docker pull docker.io/mirrorgooglecontainers/kube-controller-manager-amd64:v1.14.3
docker tag docker.io/mirrorgooglecontainers/kube-controller-manager-amd64:v1.14.3 k8s.gcr.io/kube-controller-manager-amd64:v1.14.3

docker pull docker.io/mirrorgooglecontainers/kube-scheduler-amd64:v1.14.3
docker tag docker.io/mirrorgooglecontainers/kube-scheduler-amd64:v1.14.3 k8s.gcr.io/kube-scheduler-amd64:v1.14.3

docker pull docker.io/mirrorgooglecontainers/kube-proxy-amd64:v1.14.3
docker tag docker.io/mirrorgooglecontainers/kube-proxy-amd64:v1.14.3 k8s.gcr.io/kube-proxy-amd64:v1.14.3

docker pull docker.io/mirrorgooglecontainers/pause-amd64:3.1
docker tag docker.io/mirrorgooglecontainers/pause-amd64:3.1 k8s.gcr.io/pause:3.1

docker pull docker.io/mirrorgooglecontainers/etcd-amd64:3.2.18
docker tag docker.io/mirrorgooglecontainers/etcd-amd64:3.2.18 k8s.gcr.io/etcd-amd64:3.2.18

docker pull docker.io/coredns/coredns:1.1.3
docker tag docker.io/coredns/coredns:1.1.3 k8s.gcr.io/coredns:1.1.3



kubeadm init  --kubernetes-version=1.14.3  --pod-network-cidr=10.244.0.0/16
