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
                sh '''
                    echo "Building JAR (skipping clean)..."
                    mvn package -DskipTests
                '''
            }
        }

        stage('Setup Buildx') {
            steps {
                sh '''
                    docker buildx create --name multiarch --use || echo "Builder exists"
                    docker buildx inspect --bootstrap
                '''
            }
        }

        stage('Build & Push Docker for ARM') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin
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
                        if ! command -v kubectl &> /dev/null; then
                            curl -LO "https://dl.k8s.io/release/v1.28.0/bin/linux/amd64/kubectl"
                            chmod +x kubectl
                            mv kubectl /usr/local/bin/
                        fi

                        kubectl --kubeconfig="$KUBECONFIG" apply -f deployment.yaml
                        kubectl --kubeconfig="$KUBECONFIG" set image deployment/learnk3s learnk3s=${DOCKER_IMAGE}:${IMAGE_TAG}
                        kubectl --kubeconfig="$KUBECONFIG" rollout status deployment/learnk3s --timeout=180s
                    '''
                }
            }
        }

        stage('Check Status') {
            steps {
                withCredentials([file(credentialsId: 'k3s-kubeconfig', variable: 'KUBECONFIG')]) {
                    sh '''
                        kubectl --kubeconfig="$KUBECONFIG" get pods
                        kubectl --kubeconfig="$KUBECONFIG" get svc
                        echo ""
                        echo "============================================"
                        echo "Access: http://${PI_IP}:30081"
                        echo "Health: http://${PI_IP}:30081/actuator/health"
                        echo "============================================"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "✅ Deployment successful!"
        }
        failure {
            echo "❌ Deployment failed! Check logs above."
        }
    }
}