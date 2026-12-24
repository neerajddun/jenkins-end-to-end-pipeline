pipeline {

    agent any 

    tools { 

        maven 'Maven 3.8.7'
        jdk 'jdk 21'
    }

     environment {

        EKS_CLUSTER = "test-cluster" 
        ECR_REGISTRY = "092004973630.dkr.ecr.ap-southeast-1.amazonaws.com"
        APP_NAME = "my-repo"
        IMAGE_TAG = "v1.${BUILD_NUMBER}"
    }

    stages {

        stage ('Checkout') {

            steps {

                checkout scm 
            }
        }

        stage ('Unit Test') {

            steps {

                sh 'mvn test'
            }
        }

        stage ('Integration Test') {

            steps {

                sh 'mvn clean verify -DskipTests -B'
            }
        }

        stage ('Build') {

            steps {

                sh 'mvn clean install -DskipTests'
            }
        }

        stage('Trivy Filesystem Scan') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
                    sh '''
                        trivy fs \
                        --scanners vuln,secret,misconfig \
                        --exit-code 1 \
                        --severity CRITICAL \
                        --no-progress \
                        .
                    '''
                }
            }

            post {
                always {
                    sh '''
                        trivy fs \
                        --scanners vuln,secret,misconfig \
                        --exit-code 0 \
                        --severity HIGH,CRITICAL \
                        --format json \
                        --output trivy-fs-report.json \
                        --no-progress \
                        .
                    '''

                    archiveArtifacts(
                        artifacts: 'trivy-fs-report.json',
                        fingerprint: true
                    )
                }
            }
        }

        stage('SonarQube Scan') {
            
            steps {

                withSonarQubeEnv('SonarQube') {
                   
                   sh 'mvn clean verify sonar:sonar'

                }   
            }
        }

        stage('Quality Gate') {
            steps {
                sleep(time: 15, unit: 'SECONDS')

                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
        
        stage('Publish to Nexus') {
          
          steps {
           
            configFileProvider([configFile(fileId: '26695029-1195-4570-b123-542dceb960d4', variable: 'MAVEN_SETTINGS')]) {
            sh 'mvn -s $MAVEN_SETTINGS clean deploy -DskipTests'
       
        }
    }
}


        stage ('Docker Image') {

            steps {

                sh "docker build -t ${APP_NAME}:${IMAGE_TAG} ."
                sh "docker tag ${APP_NAME}:${IMAGE_TAG} ${ECR_REGISTRY}/${APP_NAME}:${IMAGE_TAG}"
                sh "docker tag ${APP_NAME}:${IMAGE_TAG} ${ECR_REGISTRY}/${APP_NAME}:latest"
            }

        }
        
        stage('Dependency Check') {
            steps {
              
               sh 'mkdir -p owasp-report'
               withCredentials([string(credentialsId: 'nvd-api-key', variable: 'NVD_API_KEY')]) {
               
                dependencyCheck additionalArguments: "--nvdApiKey ${NVD_API_KEY} --scan . --format ALL --out owasp-report", odcInstallation: 'OWASP-DC'
               }
                 
                dependencyCheckPublisher(
                pattern: 'owasp-report/dependency-check-report.xml'
                )
            }
        } 


        stage('Trivy Image Scan') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
                    sh """
                        trivy image \
                        --exit-code 1 \
                        --severity CRITICAL \
                        --no-progress \
                        ${APP_NAME}:${IMAGE_TAG}
                    """
                }
            }

            post {
                always {
                    sh """
                        trivy image \
                        --exit-code 0 \
                        --severity HIGH,CRITICAL \
                        --no-progress \
                        --format json \
                        --output trivy-report.json \
                        ${APP_NAME}:${IMAGE_TAG}
                    """

                    archiveArtifacts(
                        artifacts: 'trivy-report.json',
                        fingerprint: true
                    )
                }
            }
        }

        stage ('Docker push') {

            steps {

                script {
                     
                    withCredentials([aws(accessKeyVariable: 'AWS_ACCESS_KEY_ID', credentialsId: 'aws-creds', secretKeyVariable: 'AWS_SECRET_ACCESS_KEY')]) {
                     
                     sh """

                    aws ecr get-login-password --region ap-southeast-1 | docker login --username AWS --password-stdin ${ECR_REGISTRY}
                    docker push ${ECR_REGISTRY}/${APP_NAME}:${IMAGE_TAG}   
                    docker push ${ECR_REGISTRY}/${APP_NAME}:latest
                     
                     """

                    }

                }
            }  
        }

        stage('Update GitOps manifest') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'github-creds', passwordVariable: 'GIT_TOKEN', usernameVariable: 'GIT_USER')]) {
                  
                   sh '''
                     git config user.name "jenkins-ci"
                     git config user.email "jenkins@ci.local"
                     git pull  https://$GIT_USER:$GIT_TOKEN@github.com/neerajddun/jenkins-end-to-end-pipeline.git master
                     sed -i "s|image: .*|image: $ECR_REGISTRY/$APP_NAME:$IMAGE_TAG|" k8s/deployment.yaml
                     git add k8s/deployment.yaml
                     git commit -m "Update image to $IMAGE_TAG [skip ci]"
                     git push https://$GIT_USER:$GIT_TOKEN@github.com/neerajddun/jenkins-end-to-end-pipeline.git HEAD:master
                   '''
                }
            }
        } 
    } 

    post {
       
       always {

        cleanWs()
        }
    }

}