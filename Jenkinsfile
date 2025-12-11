// STEP 1

// pipeline {
//     agent any
//     stages {
//         stage('Build') {
//             steps {
//                 echo "Building the project..."
//                 sh 'ls -la'
//             }
//         }
//         stage('Test') {
//             steps {
//                 echo "Running tests..."
//             }
//         }
//         stage('Deploy') {
//             steps {
//                 echo "Deploying the project..."
//             }
//         }
//     }
// }

// STEP 2

pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'itpacific45/node-web-app'
        // DOCKER_CREDENTIALS_ID = 'docker-hub-credential-id'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    dockerImage = docker.build("${DOCKER_IMAGE}:latest")
                }
            }
        }

        // stage('Push to Docker Hub') {
        //     steps {
        //         script {
        //             docker.withRegistry('https://index.docker.io/v1/', DOCKER_CREDENTIALS_ID) {
        //                 dockerImage.push('latest')
        //             }
        //         }
        //     }
        // }

        stage('Deploy to Local Docker Host') {
            steps {
                    sh '''
                        docker rm -f node-web-app || true
                        docker run -d --name node-web-app -p 3000:3000 itpacific45/node-web-app:latest
                    '''
        }
     }
    }
}
