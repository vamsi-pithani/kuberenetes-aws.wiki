# Setup Kubernetes on Amazon EKS

here we are setting up of eks cluster from cli by creating a bootstrap server( aws ec2 t2 micro) rather than create a cluster using eks gui becoz we need to create a bootstrap image and we need to maintain them. 

best practice is creating a boot strap image and create the cluster using cli 
here master node is maintained by aws itself. 
 "/home/ec2-user/.kube/config" is the configuration file when we try to execute kubectl command i.e., kubectl lookafter for masternode in this configuration and able to communicate with it but in this method master node is maintained by aws itself and not visible in ec2 dashboard

You can follow same procedure in the official  AWS document [Getting started with Amazon EKS – eksctl](https://docs.aws.amazon.com/eks/latest/userguide/getting-started-eksctl.html)   

#### Pre-requisites: 
  - an EC2 Instance  (for  boot strap server)

#### AWS EKS Setup 
1. Setup kubectl   
   a. Download kubectl version 1.20  
   b. Grant execution permissions to kubectl executable   
   c. Move kubectl onto /usr/local/sbin   
   d. Test that your kubectl installation was successful    
   ```sh 
   curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.19.6/2021-01-05/bin/linux/amd64/kubectl
   chmod +x ./kubectl
   mv ./kubectl /usr/local/sbin 
   kubectl version --short --client
   ```
2. Setup eksctl ( tool for setting up of eks)   
   a. Download and extract the latest release   
   b. Move the extracted binary to /usr/local/sbin   
   c. Test that your eksclt installation was successful   
   ```sh
   curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
   sudo mv /tmp/eksctl /usr/local/sbin
   eksctl version
   ```
  
3. Create an IAM Role and attache it to EC2 instance    
   `Note: create IAM user with programmatic access if your bootstrap system is outside of AWS`   
   IAM user should have access to   
   IAM   
   EC2   
   VPC    
   CloudFormation
   for safer side add administrator access also 

4. Create your cluster and nodes 
   ```sh
   eksctl create cluster --name cluster-name  \
   --region region-name \
   --node-type instance-type \
   --nodes-min 2 \
   --nodes-max 2 \ 
   --zones <AZ-1>,<AZ-2>
   
   example:
   eksctl create cluster --name vamsi \
   --region ap-south-1 \
   --node-type t2.micro 
    ```
\ is not required for ending line

5. To delete the EKS clsuter 
   ```sh 
   eksctl delete cluster vamsi --region ap-south-1
or 
    eksctl delete cluster --region=ap-south-1 --name=vamsi
   ```
based on suggestions    

6. Validate your cluster using by creating by checking nodes and by creating a pod 
   ```sh 
   kubectl get nodes
   kubectl run pod tomcat --image=tomcat 
   ```
7. gettting clusters
  ```sh
    eksctl get cluster --region ap-south-1
  ```