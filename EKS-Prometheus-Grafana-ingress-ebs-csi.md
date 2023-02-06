Setup prometheus using helm

$ helm repo add prometheus-community [Prometheus Community Kubernetes Helm Charts](https://prometheus-community.github.io/helm-charts)
$ helm repo update
$ kubectl create namespace monitoring
$ helm install prometheus prometheus-community/prometheus -n monitoring
 


Setup Grafana and loki

$ helm repo add grafana [Grafana Community Kubernetes Helm Charts](https://grafana.github.io/helm-charts)
$ helm repo update


>helm install grafana-loki grafana/loki-stack -n monitoring  --set grafana.enabled=true  - - set=loki.persistence.enabled=true --set=loki.persistence.storageClassName=gp2 --set=loki.persistence.size=5Gi



This will setup grafana and loki



After that expose the grafana with the help of ingress file

To get the password of Grafana


$ kubectl get secret --namespace monitoring loki-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
By-default username is admin






- - - - – - - - - — - - - - - – - - - -  –  – - - - -  – -  –  – - -  - - -

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
   name: alb-ingress
      labels:
       app: ingress
   annotations:
       kubernetes.io/ingress.class: alb
       alb.ingress.kubernetes.io/load-balancer-name: alb-ingress
       alb.ingress.kubernetes.io/scheme: internet-facing
       alb.ingress.kubernetes.io/subnets: subnet-0e9370718b1d6fe30,subnet-0882d12e9929ce102
       alb.ingress.kubernetes.io/security-groups: sg-0508bb0b0e19f790b
       alb.ingress.kubernetes.io/load-balancer-attributes: idle_timeout.timeout_seconds=120, deletion_protection.enabled=false, routing.http.drop_invalid_header_fields.enabled=true, routing.http2.enabled=true
       alb.ingress.kubernetes.io/healthcheck-protocol: HTTP
       alb.ingress.kubernetes.io/target-type: ip
       alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}]'
       #alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80},{"HTTPS": 443}]'
       #alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:
       alb.ingress.kubernetes.io/success-codes: '404,200'
       alb.ingress.kubernetes.io/healthy-threshold-count: '2'
       alb.ingress.kubernetes.io/unhealthy-threshold-count: '3'
       alb.ingress.kubernetes.io/healthcheck-timeout-seconds: "5"
       alb.ingress.kubernetes.io/healthcheck-interval-seconds: '10'
       alb.ingress.kubernetes.io/healthcheck-path: /
       alb.ingress.kubernetes.io/target-group-attributes: deregistration_delay.timeout_seconds=30, slow_start.duration_seconds=0, stickiness.enabled=false
   
       alb.ingress.kubernetes.io/group.name: alb-ingress
       #alb.ingress.kubernetes.io/ssl-redirect: '443'
spec:
   rules:
       - http:
             paths:
                 - path: /
                   pathType: Prefix
                   backend:
                       service:
                           name: app      
                           port:
                               number: 80



apiVersion: apps/v1
kind: Deployment
metadata:
 name: application
 labels:
   app: app
spec:
 replicas: 1
 selector:
   matchLabels:
     app: app
 template:
   metadata:
     labels:
       app: app
   spec:
     containers:
     - name: app
       image: httpd
       ports:
       - containerPort: 80




---
apiVersion: v1
kind: Service
metadata:
 name: app
spec:
 selector:
   app: app
 ports:
   - port: 80
     protocol: TCP
     targetPort: 80 


Setup k8s on eks

First make a role and attach this role to eks cluster. Add following permissions/policies

AmazonEKSClusterPolicy
AmazonEKSWorkerNodePolicy
AmazonEKSServicePolicy
AmazonEKSFargatePodExecutionRolePolicy

Once a cluster is deployed .
Go to compute and add  node group and make one new role and attach following permissions

AmazonEKSWorkerNodePolicy
AmazonEC2ContainerRegistryReadOnly
AmazonEKS_CNI_Policy

Now configure Aws with your access key and secret key

For autoscaling follow the following document
Link:- https://docs.aws.amazon.com/eks/latest/userguide/autoscaling.html


Now install the nginx-ingress controller with nib and TLS on k8s
		Go for option 2 
Link:- 
https://aws.amazon.com/premiumsupport/knowledge-center/eks-access-kubernetes-services/


Now if you wants to attach pv to your deployment
Your pvc is in pending state , So you need to install the ebs-csi driver on your k8s cluster




Follow this links 
https://docs.aws.amazon.com/eks/latest/userguide/csi-iam-role.html
And 
https://docs.aws.amazon.com/eks/latest/userguide/managing-ebs-csi.html

Now your pvc should work



For more go through this video

https://youtu.be/iBYTFpoXx24