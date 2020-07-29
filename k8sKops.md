https://github.com/k8shari/DevOpsDemos/blob/master/Kubernetes/k8s-setup.md#setup-kubernetes-k8s-cluster-on-aws

valaxy


apt-get update
curl https://s3.amazonaws.com/aws-cli/awscli-bundle.zip -o awscli-bundle.zip
apt install unzip python  -y
./awscli-bundle/install -i /usr/local/aws -b /usr/local/bin/aws
/usr/local/bin/aws --version

curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
 aws s3 ls
 curl -LO https://github.com/kubernetes/kops/releases/download/$(curl -s https://api.github.com/repos/kubernetes/kops/releases/latest | grep tag_name | cut -d '"' -f 4)/kops-linux-amd64
   
 aws configure
 aws s3 mb s3://dev.k8s1.valaxy.in
 aws s3 ls
 export KOPS_STATE_STORE=s3://dev.k8s1.valaxy.in
 kops create cluster --cloud=aws --zones=us-east-1f --name=dev.k8s1.valaxy.in --dns-zone=k8s1.valaxy.in --dns private
 kops get cluster
 kops update cluster dev.k8s1.valaxy.in
 kops update cluster dev.k8s1.valaxy.in --yes
 kops get cluster
 apt-get install dnsmasq
 
 kops validate cluster
 kubectl get nodes
 kubectl run sample-nginx --image=nginx --replicas=10 -port=80
 kubectl expose pod sample-nginax --port=80 --type=LoadBalancer
### 