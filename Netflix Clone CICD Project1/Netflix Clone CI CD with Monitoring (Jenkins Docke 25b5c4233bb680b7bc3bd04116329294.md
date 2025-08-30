# Netflix Clone CI/CD with Monitoring.  (Jenkins | Docker | Kubernetes | Prometheus | Grafana | DevSecOps)

![netflix66.png](netflix66.png)

## **Project Overview**

This project is about building and deploying my own **Netflix Clone application** with a complete **CI/CD pipeline**

The goal wasn’t just to make a streaming app but to also integrate **DevSecOps practices** like quality checks, security scans, containerization, orchestration, and monitoring — to mimic a real-world production-grade environment

## **The Big Goal**

### The main goal of this project was to:

- Build a **Netflix Clone application**.
- Automate the entire **build, test, and deployment process** using Jenkins.
- Ensure **code quality and security** with SonarQube, Trivy, and OWASP Dependency Check.
- Package and ship the app with **Docker & DockerHub**.
- Orchestrate deployments using **Kubernetes**.
- Monitor the system's health using **Prometheus & Grafana**.
- Enable smart notifications through Jenkins.

In short, the goal was not just application development, but creating a

**full DevSecOps pipeline with monitoring**

## **How I Achieved It (Illustration)**

### let’s use this illustration:

 *Think of this project as building a “Movie Theater Franchise” instead of just one cinema hall.*

1. **The Script (Code in GitHub)**
    - My Netflix clone code is like the *movie script*. It’s the foundation of everything.
    - I stored it safely on GitHub for collaboration and version control.
2. **The Director (Jenkins CI/CD)**
    - Jenkins is the *director,* making sure every movie follows the script perfectly.
    - Whenever changes are pushed to GitHub, Jenkins automatically triggers:
        - **Quality Checks** → SonarQube inspects the code.
        - **Security Checks** → Trivy & OWASP check for vulnerabilities.
        - **Packaging** → Docker builds a container image.
        - **Release** → DockerHub stores the image for later use.
3. **The Cinemas (Kubernetes Cluster)**
    - Kubernetes is like opening multiple cinemas (pods) to run the movie (app).
    - If one cinema (pod) breaks, another immediately replaces it.
    - If there’s more audience (traffic), Kubernetes automatically opens new cinemas.
4. **The Control Room (Prometheus & Grafana)**
    - Prometheus = data collection (who’s watching, where issues are).
    - Grafana = dashboards (visual representation of metrics).
    - I used them to monitor Jenkins, Node Exporter, and the Netflix app.
5. **The Announcer (Notifications)**
    - Jenkins notifies me instantly via **WhatsApp (Twilio integration)** about builds passing or failing.
    
    ## **What I Achieved**
    
    ### A fully automated CI/CD pipeline.
    
    Integrated DevSecOps security checks.
    
     Application packaged and deployed with Docker & Kubernetes.
    
     Centralized monitoring with Prometheus & Grafana.
    
     Smart notification system (WhatsApp via Twilio).
    

## **Deployment Steps**

[Untitled](Untitled%2025b5c4233bb680f7867cfb548690e0d2.csv)

# **Complete Jenkins pipeline script**

```
pipeline {
agent any

tools {
    jdk 'jdk17'
    nodejs 'node16'
}

environment {
    SCANNER_HOME = tool 'sonar-scanner'
}

stages {
    stage('Clean Workspace') {
        steps {
            cleanWs()
        }
    }

    stage('Checkout from Git') {
        steps {
            git branch: 'main', url: '<https://github.com/inijoy/Netflix.git>'
        }
    }

    stage('SonarQube Analysis') {
        steps {
            withSonarQubeEnv('sonar-server') {
                sh '''$SCANNER_HOME/bin/sonar-scanner \\
                    -Dsonar.projectName=Netflix \\
                    -Dsonar.projectKey=Netflix'''
            }
        }
    }

    stage('Quality Gate') {
        steps {
            script {
                waitForQualityGate abortPipeline: false, credentialsId: 'Sonar-token'
            }
        }
    }

    stage('Install Dependencies') {
        steps {
            sh "npm install"
        }
    }

    stage('OWASP FS SCAN') {
        steps {
            dependencyCheck additionalArguments: '''
                --nvdApiKey be318f22-d515-407b-9d57-9677dabfa6c2
                --scan .
            ''', odcInstallation: 'DP-Check'
            dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
        }
    }

    stage('TRIVY FS SCAN') {
        steps {
            sh "trivy fs . > trivyfs.txt"
        }
    }

    stage('Docker Build & Push') {
        steps {
            script {
                withDockerRegistry(credentialsId: 'docker', toolName: 'docker') {
                    sh "docker build --build-arg TMDB_V3_API_KEY=81af27fa5a4e443d6ae69423cedf55bd -t netflix ."
                    sh "docker tag netflix adminhijo/netflix:latest"
                    sh "docker push adminhijo/netflix:latest"
                }
            }
        }
    }

    stage('TRIVY Image Scan') {
        steps {
            sh "trivy image adminhijo/netflix:latest > trivyimage.txt"
        }
    }

    stage('Deploy to Container') {
        steps {
            sh 'docker rm -f netflix || true'
            sh 'docker run -d --name netflix -p 8081:80 adminhijo/netflix:latest'
        }
    }

    stage('Deploy to Kubernetes') {
        steps {
            script {
                dir('Kubernetes') {
                    withKubeConfig(
                        caCertificate: '',
                        clusterName: '',
                        contextName: '',
                        credentialsId: 'k8s',
                        namespace: '',
                        restrictKubeConfigAccess: false,
                        serverUrl: ''
                    ) {
                        sh 'kubectl apply -f deployment.yml'
                        sh 'kubectl apply -f service.yml'
                    }
                }
            }
        }
    }
}

post {
    always {
        // --- Email Notification ---
        emailext attachLog: true,
            subject: "Jenkins Build: ${currentBuild.result}",
            body: "Project: ${env.JOB_NAME}<br/>" +
                  "Build Number: ${env.BUILD_NUMBER}<br/>" +
                  "Status: ${currentBuild.result}<br/>" +
                  "URL: ${env.BUILD_URL}<br/>",
            to: 'okorieiniabasi@gmail.com',
            attachmentsPattern: 'trivyfs.txt,trivyimage.txt'

        // --- WhatsApp Notification ---
        withCredentials([usernamePassword(credentialsId: 'twilio-creds',
                                         usernameVariable: 'TWILIO_SID',
                                         passwordVariable: 'TWILIO_AUTH')]) {
            script {
                def from = "whatsapp:+14155238886"  // Twilio Sandbox WhatsApp Number
                def to = "whatsapp:+2348060147621"  // Your WhatsApp number
                def body = "🔔 Jenkins build ${currentBuild.result}!\\n" +
                           "Project: ${env.JOB_NAME}\\n" +
                           "Build Number: ${env.BUILD_NUMBER}\\n" +
                           "URL: ${env.BUILD_URL}"

                sh """
                curl -X POST <https://api.twilio.com/2010-04-01/Accounts/${TWILIO_SID}/Messages.json> \\
                    --data-urlencode "From=${from}" \\
                    --data-urlencode "Body=${body}" \\
                    --data-urlencode "To=${to}" \\
                    -u ${TWILIO_SID}:${TWILIO_AUTH}
                """
            }
        }
    }
}

```

# **Conclusion**

This project successfully demonstrated the **end-to-end implementation of a modern CI/CD pipeline** with monitoring, security scanning, and notifications.

We started by provisioning AWS EC2 instances and installing core services, including **Jenkins, SonarQube, Docker, Trivy, Prometheus, and Grafana. We** then extended this setup with **Twilio WhatsApp notifications** and finally explored **Kubernetes provisioning** for container orchestration.

## **Key Achievements:**

1. **Automated CI/CD Pipeline** – Jenkins orchestrated code build, dependency checks, Docker image build & push, image scanning with Trivy, and deployment.
2. **Code Quality & Security** – SonarQube integrated seamlessly to analyze code, and OWASP Dependency Check provided vulnerability reporting.
3. **Containerization & Image Management** – Docker was used for packaging and pushing images to DockerHub.
4. **Security Scanning** – Trivy identified vulnerabilities at the image level before deployment.
5. **Monitoring & Observability** – Prometheus & Grafana dashboards provided visibility into Jenkins, EC2 metrics, and node exporters.
6. **Notifications** – Twilio WhatsApp integration delivered real-time Jenkins build status alerts.
7. **Exploration of Kubernetes** – Set up of a basic master-worker cluster, networking with Calico, and node management.

## **Challenges Faced & Solutions:**

- SMTP blocked in AWS → Used **Twilio WhatsApp API**.
- NVD API dependency errors → Updated OWASP Dependency Check + API Key.
- Cost concerns on AWS → Halted extended Kubernetes deployment to control billing.

## **Learning Outcome:**

This project has been a hands-on journey through **DevOps tools and best practices**, touching on **CI/CD automation, security, monitoring, and orchestration**. The pipeline already demonstrates a strong **real-world DevOps workflow**.

> Disclaimer:
> 
> 
> This is a personal portfolio project created purely for educational and demonstration purposes.
> 
> It is inspired by the functionality of modern video streaming platforms.
> 
> This project currently does not host or stream copyrighted content.
> 

Created by Iniabasi Okorie

Not for unauthorized distribution

[linkedin.com/in/iniabasiokorie](http://linkedin.com/in/iniabasiokorie)