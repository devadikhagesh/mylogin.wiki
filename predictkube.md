Make your Kubernetes autoscaling proactivе
 

Step 1: First setup the keda on kubernetes cluster.

$ helm repo add kedacore [Helm charts for KEDA](https://kedacore.github.io/charts) 

$ helm repo update

$ kubectl create namespace keda
$ helm install keda kedacore/keda --namespace keda

Now, create a API Key for kubernetes auth: [PredictKube Autoscaler For Kubernetes Autoscaling | Dysnix.com](https://predictkube.com/#popup:api) 

 

Step 2: Create PredictKube Credentials secret

API_KEY="<change-me>"
$ kubectl create secret generic predictkube-secrets --from-literal=apiKey=${API_KEY}

Create a file for scaledobject config
$ vi scaledobject.yml

Step 3: Configure Predict Autoscaling



apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata:
  name: keda-trigger-auth-predictkube-secret
spec:
  secretTargetRef:
  - parameter: apiKey
    name: predictkube-secrets
    key: apiKey
---
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: example-app-scaler
spec:
  scaleTargetRef:
    name: example-app
  pollingInterval: 60
  cooldownPeriod: 300
  minReplicaCount: 3
  maxReplicaCount: 50
  triggers:
  - type: predictkube
    metadata:
      predictHorizon: "1h"
      historyTimeWindow: "1d"  # We recommend using a minimum of a 7-14 day time window as historical data
      prometheusAddress: http://prometheus-server.monitoring:9090
      query: sum(container_cpu_usage_seconds_total{pod=~"demo-app-.*"})
      queryStep: "2m" # Note: query step duration for range prometheus queries
      threshold: '20' # Value to start scaling for
    authenticationRef:
      name: keda-trigger-auth-predictkube-secret
 

$ kubectl create -f  scaledobject.yml --namespace <namespace-name>

Check the output for created scaled object 


 


Now, put some load on application containers so that it will be saved as a historic data.

 

As, we have configured for 1 day history. New pod/container created.