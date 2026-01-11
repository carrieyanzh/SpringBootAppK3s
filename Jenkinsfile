pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    environment {
        DOCKER_IMAGE = 'carrieyanzh/learnk3s'
        IMAGE_TAG = "${BUILD_NUMBER}"
        PI_IP = '192.168.1.122'
    }

    stages {
        stage('Build JAR') {
            steps {
                sh 'mvn package -DskipTests'
            }
        }

        stage('Build & Push Docker') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin
                        docker buildx create --name multiarch --use || echo "Builder exists"
                        docker buildx build --platform linux/arm64 \
                            -t ${DOCKER_IMAGE}:${IMAGE_TAG} \
                            -t ${DOCKER_IMAGE}:latest \
                            --push .
                    '''
                }
            }
        }

        stage('Deploy to K3s') {
            steps {
                withCredentials([file(credentialsId: 'k3s-kubeconfig', variable: 'KUBECONFIG')]) {
                    sh '''
                        kubectl --kubeconfig="$KUBECONFIG" apply -f deployment.yaml
                        kubectl --kubeconfig="$KUBECONFIG" delete pod -l app=learnk3s --force --grace-period=0 || true
                        echo "✅ Deployment triggered!"
                    '''
                }
            }
        }

        stage('Show Info') {
            steps {
                sh '''
                    echo "============================================"
                    echo "✅ BUILD SUCCESSFUL!"
                    echo "============================================"
                    echo "App URL: http://${PI_IP}:30081"
                    echo ""
                    echo "Note: App takes 2-3 minutes to start on Raspberry Pi"
                    echo "Check status: ssh pi@${PI_IP} 'sudo k3s kubectl get pods'"
                    echo "============================================"
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Pipeline completed successfully!"
        }
        failure {
            echo "❌ Pipeline failed!"
        }
    }
}