# helm

Helm Charts
===========
1. Build the image
2. Run the image
- we have open source database liek redis,rabbitmq
- Like this we have open source manifest files

we have 2 adavanatges using helm
1. install applications into kubernates, it is like a package manager
2. templatise kubernates manifest files

installing helm
------------
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod 700 get_helm.sh
./get_helm.sh

how to use helm
================
- It is package manger for k8s like we have sudo for rhel and helm for k8s
- chart.yaml this is the imp file
- Templates floder next
-  values.yaml
we have synatx for placehloders
ex: I want to change deployement file values for replica. we need to create a section on values file 
{{ .Values.deployement.replicas }}

helm install nginx . --> . means pwd

helm list 
nginx is running in default namespace

helm upgrade nginx . ---> upgrade to latest version
to check running --> helm list
helm histroy nginx --> to check histroy based opn revisons
helm rollback nginx ---> It will rollback to previous version
helm unistall nginx --> for unstallation

It is useful for CICD automation

add helm repo and install the applcations charts

Roboshop
==============
1.for statefull set we need install drivers
2.add permission to ec2
3.create storage class