# Setup Kubernetes (K8s) Cluster on AWS
PREREQUISITES

 1.EC2 INSTANCE

 2.CREATE an IAM user/role  with Route53, EC2, IAM and S3 full access and attach IAM role to ec2 instance
```sh
   # Note: If you create IAM user with programmatic access then provide Access keys. Otherwise region information is enough
   aws configure
```
 3.CREATE  a hosted zone under dns management in ROUTE53
```sh
   Route53 --> hosted zones --> created hosted zone  
   Domain Name:any name.com/net
   Type: Private hosted zone for Amazon VPC
```


1. Create EC2 instance ( for bootstrap server)
2. Check for AWSCLI
```sh
   aws --version
```

3. Install kops on ec2 instance
```sh
   curl -LO https://github.com/kubernetes/kops/releases/download/$(curl -LO  https://github.com/kubernetes/kops/releases/download/1.15.0/kops-linux-amd64)
   chmod +x kops-linux-amd64

   sudo mv kops-linux-amd64 /usr/local/bin/kops
```
4. Make s3 bucket i.e., bucket name =clusters.dev.dnsname.com
```sh
  aws s3 mb s3://clusters.dev.vamsi.com
```
5. Expose environment variable:
```sh
  export KOPS_STATE_STORE=s3://clusters.dev.amar.com
```

6. Install kubectl on ec2 instance
```sh
    curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
    chmod +x ./kubectl
    sudo mv ./kubectl /usr/local/bin/kubectl
``` 
6. Create sshkeys before creating cluster
```sh
    ssh-keygen
```
7. preserve attributes and copy directories along with sub-directories to sbin 
```sh
sudo cp -pr /usr/local/bin/kops /usr/local/sbin
sudo cp -pr /usr/local/bin/kubectl /usr/local/sbin
```
8.Install docker
```sh
sudo yum install docker
```
9. Create kubernetes cluster definitions on S3 bucket ( zones = ap-south-1b/ availabiltyzone of ec2), cluster name = useast1.dev.vamsi.com
and dns = vamsi(name).com
```sh
 kops create cluster --zones=ap-south-1b clusters.dev.vamsi.com --dns-zone=vamsi.com --dns private
   (or)
 /usr/local/bin/kops create cluster --zones=ap-south-1b clusters.dev.vamsi.com --dns-zone=vamsi.com --dns private 
```

10. If you wish to update the cluster worker node sizes use below command 
   
```sh 
   kops edit ig --name=CHANGE_TO_CLUSTER_NAME nodes
```

11. Create kubernetes cluster
    
```sh
    kops update cluster --name clusters.dev.vamsi.com --yes
   (or)
   /usr/local/bin/kops update cluster --name clusters.dev.vamsi.com --yes   
```

12. Validate your cluster
```sh
      kops validate cluster
```

13. To list nodes
```sh
   kubectl get nodes
```

14. To delete cluster 
```sh
     kops delete cluster clusters.dev.vamsi.com --yes
```


***
The whole thing can be done with script for (step 1 to 11) also after pre-requistes
```sh
#!/bin/bash
#check for aws version
aws --version

#download kops from git repository
echo "downloading kops"
curl -LO https://github.com/kubernetes/kops/releases/download/$(curl -LO  https://github.com/kubernetes/kops/releases/download/1.15.0/kops-linux-amd64)

#changing permissions
chmod +x kops-linux-amd64

#moving files to usr/local
sudo mv kops-linux-amd64 /usr/local/bin/kops

#creating a s3 bucket using aws cli
echo "please provide dns name"
read a
aws s3 mb s3://clusters.dev.$a.com

export KOPS_STATE_STORE=s3://clusters.dev.$a.com

curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl

chmod +x ./kubectl

sudo mv ./kubectl /usr/local/bin/kubectl

ssh-keygen

sudo cp -pr /usr/local/bin/kops /usr/local/sbin
sudo cp -pr /usr/local/bin/kubectl /usr/local/sbin

sudo yum install docker
echo " provide zone name like ap-south-1a "
read b

kops create cluster --zones=$b clusters.dev.$a.com --dns-zone=$a.com --dns private

kops update cluster --name clusters.dev.$a.com --yes

kops validate cluster
```
                       

***
  
#### Deploying Nginx pods on Kubernetes
1. Deploying Nginx Container
    ```sh
    kubectl run sample-nginx --image=nginx --replicas=2 --port=80
    # kubectl run simple-devops-project --image=yankils/simple-devops-image --replicas=2 --port=8080
    kubectl get pods
    kubectl get deployments
   ```

1. Expose the deployment as service. This will create an ELB in front of those 2 containers and allow us to publicly access them.
   ```sh
   kubectl expose deployment sample-nginx --port=80 --type=LoadBalancer
   # kubectl expose deployment simple-devops-project --port=8080 --type=LoadBalancer
   kubectl get services -o wide
   ```
