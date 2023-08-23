GitHub Actions is a powerful new addition to GitHub and a convenient way for running your CI/CD workflows. Setup the self hosted runner dynamically on kubernetes pods:

 

Step 1:  Create a personal access token (PAT) to authenticate with Github Account.

 

Step 2: Deploy a github runner operator on the kubernetes cluster.

 

$ helm install runner ./[github-action-runner-operator](https://github.com/bhavishyari/github-runner/tree/dev/github-actions-runner-operator) -n runner

$ kubectl get all -n runner    //to check all the resources created with helm.

 

Step 3: Create a manifest file for GithubActionsRunner.

 

$ kubectl create -f [githubactions.yml](https://github.com/bhavishyari/github-runner/blob/dev/githubaction.yml) -n runner

$ kubectl describe githubactionrunner -n runner  //to check the github action runner status.

$ Kubectl get pods -n runner   \\ wait for the pods to be running


 

$ kubectl logs -f <pod-name> -n runner // check whether your pod successfully authenticated with your github account. 

 


 

 

Step 4:  Create a repository in your github organization. 

 

Step 5: Go to Github Organization setting → Actions → Runner 

 

You should see self hosted runner in IDLE STATUS.

 

Step 6:  Commit code simultaneously in 2 repositories to check whether your runner is working fine or not.