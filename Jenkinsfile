// STEP 1

pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo "Building the project..."
                sh 'ls -la'
            }
        }
        stage('Test') {
            steps {
                echo "Running tests..."
            }
        }
        stage('Deploy') {
            steps {
                echo "Deploying the project..."
            }
        }
    }
}

// STEP 2

// pipeline {
//     agent any

//     environment {
//         DOCKER_IMAGE = 'itpacific45/node-web-app'
//     }

//     stages {
//         stage('Checkout') {
//             steps {
//                 checkout scm
//             }
//         }

//         stage('Build Docker Image') {
//             steps {
//                 script {
//                     dockerImage = docker.build("${DOCKER_IMAGE}:latest")
//                 }
//             }
//         }

//         stage('Deploy to Local Docker Host') {
//             steps {
//                 sh '''
//                     docker rm -f node-web-app || true
//                     docker run -d --name node-web-app -p 3000:3000 itpacific45/node-web-app:latest
//                 '''
//             }
//         }

//         stage('Test Stage') {
//     steps {
//         echo "Jenkinsfile is working"
//     }
// }
//     }
// }
