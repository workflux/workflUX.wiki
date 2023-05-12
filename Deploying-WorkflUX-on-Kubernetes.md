Instructions on how to deploy WorkflUX on [Kubernetes](https://kubernetes.io/).

# Prerequisits
For these instructions you need a working Kubernetes cluster. You can use [Minikube](https://minikube.sigs.k8s.io/docs/start/) to test WorkflUX on Kubernetes.    
All files can be found [here](https://github.com/workflux/workflUX/tree/kubernetes/kube).

# Tools
## Docker
For the setup of WorkflUX on a Kubernetes cluster [Docker](https://www.docker.com/) is used to create the container images which are needed for running applications on a Kubernetes cluster.

## Kubernetes
Obviously Kubernetes is needed for running WorkflUX on  Kubernetes Cluster. You should be familiar with the concepts of Kubernetes as well as with the command line tool [kubectl](https://kubernetes.io/docs/reference/kubectl/) 

## Workflow engine
WorkflUX needs a workflow engine to which it can pass the workflows for execution. For a deployment which is not on a Kubernetes Cluster [cwltool](https://github.com/common-workflow-language/cwltool) is great. But cwltool and Kubernetes are not compatible with each other so WorkflUX needs a new workflow engine in order to execute workflows.
Therefore a few workflow engines were tested and the result was that [Toil](https://toil.ucsc-cgl.org/) could be implemented in WorkflUX with relatively low configuration effort. Toil could be implemented in two ways, which are described in the sections below. 

### Toil in command line
This option has the advantage that it is quick and easy to implement. Plus the complexity of the setup is relatively low.   
The disadvantage of this option is that Toil is not be scalable independently of WorkflUX. Especially when executing large workflows Toil will need more ressources but WorkflUX will not. With this setup it will not be possible to give Toil more ressources and WorkflUX not (because it does not need them). So the advantages of Kubernetes can not be fully exploited.   
To use Toil as workflow engine in WorkflUX the EXEC-Profile has to be changed. Since the bash commands of Toil will be used to execute the workflows, the type of the EXEC-Profile has to be bash. The Toil command are similar to the commands of cwltool.    
Since Kubernetes executes containers we  have to create a container image which contains WorkflUX and Toil. This [image](https://hub.docker.com/layers/rewo/wf/toil-cli/images/sha256-439651e05d4d1ea298f05f259929783786ee00cb06f3783cf75850c56dd7d24f?context=repo) can be found on [Docker Hub](https://hub.docker.com/).    
For deploying WorkflUX on Kubernetes a [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) and a [Service](https://kubernetes.io/docs/concepts/services-networking/service/) is needed. These yaml files can be found [here](https://github.com/workflux/workflUX/tree/kubernetes/kube/toil-cli). In Kubernetes there are several ways to [expose a service onto an external IP](https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types). In these instructions the type [NodePort](https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport) is used because it is easy to setup. In production you may want to use another way because NodePorts have to be configured for each service. So especially if your cluster has many services, it is worth changing the type.    
Now the [Deployment](https://github.com/workflux/workflUX/blob/kubernetes/kube/toil-cli/workflux-deployment.yaml) and the [Service](https://github.com/workflux/workflUX/blob/kubernetes/kube/toil-cli/workflux-service.yaml) have to be applied to the Kubernetes cluster. You can use [kubectl](https://kubernetes.io/docs/reference/kubectl/) in order to do it.    
You can reach WorkflUX in the browser of the machine where your Kubernetes cluster is running by visiting
```
http://<cluster_ip>:<node_port>
```
   
### Toil as WES-Server
This option has the advantage that WorkflUX and the components of the Toil WES server run idependently from each other. So if one component needs more ressources Kubernetes can provide more ressources for this component without assigning more ressources to the other componentes.     
The disadvantage about this option is the complexity of the setup. But if you have experience with Kubernetes this should not be a problem.     
To use Toil as workflow engine in WorkflUX the EXEC-Profile has to be changed. Since the Toil will be running as a server independently of WorkflUX, this server and the transfer of workflows from WorkflUX to the Toil server has to be configured. The most convenient way to do so is with [Python](https://www.python.org/). Therefore the type of the EXEC-Profile has to be changed to python, the class in which these configurations are implemented and the module in which the python class is defined has to be specified in the EXEC-Profile. In the [python class](https://github.com/workflux/workflUX/blob/kubernetes/docker/toil-wes/toil-wes_exec_profile.py) it is defined that the workflow will be send to the Toil WES server. At each step that could be go wrong there will be an entry in the logs so the user can see what happens.    
To run the Toil WES server in a Kubernetes cluster a [container image](https://hub.docker.com/layers/rewo/wf/toil-wes/images/sha256-c4b8a1f45b93fb17c7eba3ec8a940cca9b872ade2ea422398e78fce3204f94ca?context=repo) is needed. With the [Dockerfile](https://github.com/workflux/workflUX/blob/kubernetes/docker/toil-wes/Dockerfile) which has the same structure as the Dockerfile which is used in the previous section, a container image for WorkflUX can be created.   
In the Kubernetes cluster WorkflUX is defined as [Deployment](https://github.com/workflux/workflUX/blob/kubernetes/kube/toil-wes/workflux-deployment.yaml) and as a [Service](https://github.com/workflux/workflUX/blob/kubernetes/kube/toil-wes/workflux-service.yaml). These configurations are similar to these in the section above. For the configuration of the Toil WES server the [docker compose file](https://toil.readthedocs.io/en/latest/running/server/wes.html#running-the-server-with-docker-compose) from the [Toil documentation](https://toil.readthedocs.io/en/latest/index.html) is used. With the tool [kompose](https://kompose.io/) a docker compose file can be translated into Kubernetes objects.
After [everything](https://github.com/workflux/workflUX/tree/kubernetes/kube/toil-wes) is up and running, you can reach WorkflUX from the browser of the machine where your Kubernetes cluster is running by visiting
```
http://<cluster_ip>:<node_port>
```

# Limitations
If you deployed this setup on Minikube do not use it in production as this is a one node cluster. You also should not use the first setup (Toil in command line) in production because this is not efficient and and is more suitable for local execution.   
If you run this setup on your own Kubernetes cluster please consider changing the NodePort type to [another type](https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types).