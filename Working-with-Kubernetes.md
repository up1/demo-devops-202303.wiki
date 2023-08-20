## Working with Kubernetes + Deployment strategies
* Rolling update strategy (RollingUpdate)
* Recreation Strategy (Recreate) 
  * Delete all pods
  * Create all pods

## More use cases
* Canary
* Blue green

## Install minikube
* [Instruction](https://github.com/up1/course-devops-workshop/wiki/Install-minikube)
* [Install kubectl](https://kubernetes.io/docs/tasks/tools/)

Check your minikube
```
$minikube status

$kubectl cluster-info
$kubectl config view
$kubectl get nodes
$kubectl get pods --all-namespaces
```

## Install Helm
* [Instruction](https://helm.sh/docs/intro/install/)

Check your Helm
```
$helm version
```

[Go to workshop ....](https://github.com/up1/demo-devops-202303/tree/main/k8s)





