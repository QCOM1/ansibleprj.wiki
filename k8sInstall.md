https://www.youtube.com/watch?v=l7gC4SgW7DU


apt-get update && apt-get install -y docker.io
systemctl enable docker.service
systemctl start  docker.service

sudo apt-get update && sudo apt-get install -y apt-transport-https curl
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
cat <<EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl


kubeadm init  --help
kubeadm init  --apiserver-advertise-address=172.31.74.96 --pod-network-cidr=192.168.0.0/16
kubectl get nodes

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

  
kubectl apply -f https://docs.projectcalico.org/v3.8/manifests/calico.yaml

kubectl get nodes
kubectl get pods -n kube-system



Node:
kubeadm join 172.31.74.96:6443 --token 9lccbc.fci0woencr19oizq     --discovery-token-ca-cert-hash sha256:5721e2a4c8fc449daafea43392c091b702840eaee99808eeaeff633c375e254b

