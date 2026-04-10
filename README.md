# Deploying Mattermost on AWS EKS
## Overview
This projects covers the deployment of Mattermost to the cloud via Kubernetes on AWS. Mattermost is an open core, self-hosted collaboration platform that offers chat, workflow automation, voice calling, screen sharing, and AI integration.

My focus when deploying this is to work with 
- Terraform EKS cluster provisioning
- Node groups, IAM roles, VPC configuration
- Kubernetes Deployments, Services, Ingress

Before we go into the deployment on kubernetes, let me show you how you can get it running locally on your machine via docker
1. Ensure you have the docker engine and docker compose installed. (Must have linux or wsl)
2. In a terminal, clone the official repo and cd to the docker directory
```
git clone https://github.com/mattermost/docker
cd docker
```
3. Create your .env by using env.example
`cp env.example .env` 
Replace with DOMAIN with localhost
4. Create required directories and set permissions
```
mkdir -p ./volumes/app/mattermost/{config,data,logs,plugins,client/plugins,bleve-indexes}
sudo chown -R 2000:2000 ./volumes/app/mattermost
```
5. Deploy Mattermost 

`docker compose -f docker-compose.yml -f docker-compose.without-nginx.yml up -d`
That config file is used because we did not use nginx. Go to `http://localhost:8065/` and access your application.
6. To shut down deployment

`docker compose -f docker-compose.yml -f docker-compose.without-nginx.yml down`

## Deploying Mattermost to EKS
### Creating AWS environments
The terraform scripts will deploy your cluster and s3 buckets. 
Assuming you have terraform and aws cli installed, then on the terraform directory, run the following commands
```
terraform init
terraform plan
terraform validate
terraform apply
```
I created an IAM user and gave the permission of **AmazonS3FullAccess** to the user and then created an Access key to use later on. 
I used pre-existing roles for the cluster and nodegroup. This roles are very vital to the project as it ensures you can your clusters can communicate with your load balancers and all your resources are properly connected together
For the Cluster roles, ensure the following policies are attached
- AmazonEKSBlockStoragePolicy
- AmazonEKSClusterPolicy
- AmazonEksComputePolicy
- AmazonEKSLoadbalancingPolicy
- AmazonEKSNetworkingPolicy
![Cluster-role-iamge](images/mat1.png)
For the Node role, ensure the following policies are attached
- AmazonEC2ContainerRegistryPullOnly
- AmazonEKS_CNI_Policy
- AmazonEKSWorkerNodeMinimalPolicy
- AmazonEKSWorkerNodePolicy
- AmazonElasticContainerRegistryPublicReadOnly
![Cluster-role-iamge](images/mat2.png)
You could decide to add this to your terraform scripts

### Installing the mattermost operator
To move on to this step, ensure the kubectl command is installed on your local machine
Now, do the following to install the mattermost operator
1. Connect your cluster t your local kubeconfig file using this command
`aws eks update-kubeconfig --region <region> --name <your-cluster-name> --profile <your-profile-name>`
2. Verify its working using this command `kubectl config current-context`. If it shows minikube or docker-desktop, then it is not successful. It ought to show the arn of your cluster
3. Install Helm (version 3.13.0 or later). You could use the commands below to get the script to have helm working on your machine
```
$ curl -LO https://git.io/get_helm.sh
$ chmod 700 get_helm.sh
$ ./get_helm.sh
```
You could also refer to the [Helm Official Documentation](https://helm.sh/docs/v2/using_helm/)
4. Add the Mattermost helm repository 
```
helm repo add mattermost https://helm.mattermost.com
```
5. Go to the directory where the config.yaml is or copy the config.yaml to the root directory
6. Create a namespace for the mattermost operator
```
kubectl create ns mattermost-operator
```
7. Now, install the mattermost operator using the commands below
```
helm install mattermost-operator mattermost/mattermost-operator -n mattermost-operator -f config.yaml
```
### Installing the nginx controller
The best option in downloading this ingress controller is helm. Use the commands below to start the installation
```
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  --namespace ingress-nginx --create-namespace
  ```
It will install the controller in the ingress-nginx namespace, creating that namespace if it doesn't already exist.

After this is successful, run this command to get your ingress hostname.
`kubectl get ingress -n mattermost-operator`

We will be using that url later on. 

### Deploy Mattermost
1. Using the mattermost-installation.yaml in this repo, replace some of the values with your own.
For host under ingress, ensure you place your ingress hostname there. 
2. Also ensure your S3 configuration is done properly. Use the access keys you created on aws. 
3. To convert the key to base 64, use the following command
```
echo -n "<your-access-key>" | base64
```
4. On the mattermost-database-secret.yaml, ensure you place your database credentials there, and it must be on base 64
5. On the mattermost-filestore-secret.yaml, ensure your S3 and access keys credentails are there.
6. Run the kubectl apply command to kickstart the mattermost application
```
kubectl apply -f mattermost-installation.yaml
```
Check your active pods
```
kubectl get pods -n mattermost-operator -w
```
If the pod is active and running, then open a browser tab and paste the ingres hostname. 
Your application should be running live
![Cluster-role-iamge](images/mat3.png)
### Debugging
If pods are failing, use the kubectl logs commands to find the issue `kubectl logs <pod-name> -n mattermost-operator
Common issues are databse secrets and s3 access keys

## Destroying resources
1. Use terraform destroy to delete resources
2. Ensure clusters, node groups and vpc and its components are deleted. If you encounter issues with destruction, complete it with aws console because some resources created with kubernetes won't be deleted via terraform and since they are orphaned, it may be difficult for you to locate them
3. To avoid unnecessary costs, ensure resoures are deleted via terraform and also via the console

Feel free to connect with me on GitHub and on other socials 
- [LinkedIn](https://www.linkedin.com/in/irefohanuwa/)
- [X](https://x.com/CryptoBuzzNG)