pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'sirine277'
        IMAGE_LOCAL    = 'backend-app:latest'
        IMAGE_REMOTE   = "${DOCKERHUB_USER}/backend-app:latest"
        NETWORK        = 'devops-net'
    }

    stages {

        stage('Git') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/sirine277/DevOps-AppGestionDesProjets.git'
            }
        }

        stage('Build & Test Maven') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir('backend') {
                    sh 'docker build -t backend-app:latest .'
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials',
                                                  usernameVariable: 'DOCKER_USER',
                                                  passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker tag $IMAGE_LOCAL $IMAGE_REMOTE
                        docker push $IMAGE_REMOTE
                        docker logout
                    '''
                }
            }
        }

        stage('Deploiement MySQL') {
            steps {
                sh '''
                    docker network create $NETWORK || true

                    if [ -z "$(docker ps -q -f name=^mysql$)" ]; then
                        docker rm -f mysql || true
                        docker run -d --name mysql --network $NETWORK \
                            -e MYSQL_ROOT_PASSWORD=root \
                            -e MYSQL_DATABASE=test_db \
                            -v mysql-data:/var/lib/mysql \
                            mysql:8.0
                    fi

                    echo "Attente du demarrage de MySQL..."
                    for i in $(seq 1 60); do
                        if docker logs mysql 2>&1 | grep -q "ready for connections.*port: 3306 "; then
                            echo "MySQL est pret"
                            exit 0
                        fi
                        sleep 5
                    done
                    echo "MySQL n'a pas demarre a temps"
                    exit 1
                '''
            }
        }

        stage('Deploiement backend-app') {
            steps {
                sh '''
                    docker stop backend-app || true
                    docker rm backend-app || true

                    docker pull $IMAGE_REMOTE

                    docker run -d --name backend-app --network $NETWORK \
                        -p 8089:8080 \
                        -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/test_db?createDatabaseIfNotExist=true" \
                        -e SPRING_DATASOURCE_USERNAME=root \
                        -e SPRING_DATASOURCE_PASSWORD=root \
                        $IMAGE_REMOTE
                '''
            }
        }

        stage('Verification') {
            steps {
                sh '''
                    echo "Attente du demarrage du backend..."
                    for i in $(seq 1 24); do
                        if docker logs backend-app 2>&1 | grep -q "Started BackendApplication"; then
                            break
                        fi
                        sleep 5
                    done

                    docker ps
                    docker logs backend-app

                    docker logs backend-app 2>&1 | grep -q "Started BackendApplication"
                '''
            }
        }
    }

    post {
        success { echo 'Pipeline CD termine avec succes' }
        failure { echo 'Echec du pipeline CD' }
    }
}
