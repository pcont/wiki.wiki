Here's an expanded version of the deployment guide with images to illustrate each step. This should provide a clear, visual roadmap for automating the deployment of a Spring Boot microservices application to EKS using Jenkins Pipeline and Helm.

---

### **Overview**

The process automates the building and deployment of a Dockerized Spring Boot application to EKS using Jenkins and Helm, simplifying and standardizing Kubernetes deployments.

---

### **Pre-requisites**

Before starting, ensure you have:

1. **EKS Cluster**: Set up an EKS cluster, including VPC, subnets, and required IAM roles.

   ![EKS Cluster Setup](https://i.pinimg.com/originals/9f/6d/0c/9f6d0cf8ebdcf3c98f17632080dcf912.png)

2. **Jenkins Setup**: Install Jenkins with required plugins, tools, and access to AWS and Docker.

   ![Jenkins Dashboard](https://miro.medium.com/max/1200/1*5Pejs2DdgtKhMb2gJ5cucg.png)

3. **AWS ECR Repository**: Set up an Amazon ECR repository to store Docker images.

   ![AWS ECR](https://d1.awsstatic.com/containers/ecr/repository-diagram.c6791bb0f8d28b15be97ef215e486047d613ed94.png)

4. **Spring Boot Application with Dockerfile**: Have a Dockerfile in the Spring Boot application source code.

   ![Dockerfile Example](https://i.stack.imgur.com/5bYJl.png)

5. **Helm Chart**: Create a Helm chart for deploying the application.

   ![Helm Chart Structure](https://i.stack.imgur.com/Fr1WJ.png)

6. **Namespace in EKS**: Create a namespace for isolating the deployment.

   ```bash
   kubectl create ns helm-deployment
   ```

---

### **Pipeline Breakdown**

The Jenkins Pipeline is configured with the following stages. Each stage is illustrated to give you a visual understanding of the process:

1. **Git Cloning**:
   - The pipeline clones the Spring Boot project from GitHub or another repository.

   ![Git Clone](https://i.pinimg.com/originals/3f/47/2f/3f472fd61cdeed663041bd8bc270d7f8.png)

2. **Maven Build**:
   - The Maven build compiles the code and packages it into a JAR file using `mvn clean install`.

   ![Maven Build](https://i.ytimg.com/vi/VeMFbKn1wgs/maxresdefault.jpg)

3. **Building Docker Image**:
   - Jenkins uses the Docker Pipeline plugin to build the Docker image from the Dockerfile and tags it with `BUILD_NUMBER`.

   ![Docker Image Build](https://miro.medium.com/max/724/1*BtO5GnVvW-G13c1Q5wXRAA.png)

4. **Pushing Docker Image to ECR**:
   - Jenkins logs into AWS ECR and pushes the Docker image, using `BUILD_NUMBER` as a tag.

   ![Push to ECR](https://aws.amazon.com/containers/_images/services-aws-ecr.png)

5. **Helm Deployment to EKS**:
   - Helm deploys the application to EKS. The `helm upgrade --install` command manages the deployment in the specified namespace.

   ![Helm Deployment](https://miro.medium.com/max/1024/1*wR8tQemC-QpXrwZIGGpPbg.png)

---

### **Pipeline Code Example**

Below is the Jenkins Pipeline code used in the setup, customized to reference your ECR registry and GitHub repository.

```groovy
pipeline {
   tools {
        maven 'Maven3'
    }
    agent any
    environment {
        registry = "account_id.dkr.ecr.us-east-1.amazonaws.com/my-docker-repo"
    }
   
    stages {
        stage('Cloning Git') {
            steps {
                checkout([$class: 'GitSCM', branches: [[name: '*/master']], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[credentialsId: '', url: 'https://github.com/akannan1087/docker-spring-boot']]])     
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean install'           
            }
        }
        stage('Building image') {
            steps {
                script {
                    dockerImage = docker.build registry 
                    dockerImage.tag("$BUILD_NUMBER")
                }
            }
        }
        stage('Pushing to ECR') {
            steps {  
                script {
                    sh 'aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin account_id.dkr.ecr.us-east-1.amazonaws.com'
                    sh 'docker push account_id.dkr.ecr.us-east-1.amazonaws.com/my-docker-repo:$BUILD_NUMBER'
                }
            }
        }
        stage('Helm Deploy') {
            steps {
                script {
                    sh "helm upgrade first --install mychart --namespace helm-deployment --set image.tag=$BUILD_NUMBER"
                }
            }
        }
    }
}
```

---

### **Post-Deployment Verification**

After deploying, verify that the resources are running as expected in EKS.

- **Helm Deployment Check**:
   ```bash
   helm ls -n helm-deployment
   ```
   ![Helm List](https://helm.sh/img/helm3/helm_list.png)

- **Verify Pods and Services**:
   ```bash
   kubectl get pods -n helm-deployment
   kubectl get services -n helm-deployment
   ```
   ![Kubernetes Pods and Services](https://miro.medium.com/max/1200/1*Rm8Ut3ebRTmLckN5aezYmg.png)

- **Access the Application**:
   - Access the application using the LoadBalancer URL from the `kubectl get services` command.

   ![Application Access](https://miro.medium.com/max/1600/1*8ysI6CEx4Fe8zyWx2OnGVA.png)

---

### **Cleanup**

To avoid ongoing costs, delete the EKS cluster after testing is complete:

```bash
eksctl delete cluster --name demo-eks --region us-east-1
```

![EKS Cluster Cleanup](https://eksctl.io/assets/images/eksctl.png)

---

### **Troubleshooting Deployment Errors**

The blog notes that if there are deployment errors, particularly with Helm, downgrading to version 3.8.2 may help:

```bash
curl -L https://git.io/get_helm.sh | bash -s -- --version v3.8.2
```

![Helm Downgrade](https://helm.sh/img/helm2/helm_remove.png)

---

This illustrated guide should help you automate a CI/CD pipeline for Spring Boot microservices on EKS, combining Jenkins, Docker, Helm, and Kubernetes for a seamless deployment experience. For further details, refer to the [original blog](https://www.coachdevops.com/2023/05/how-to-deploy-springboot-microservices_13.html).