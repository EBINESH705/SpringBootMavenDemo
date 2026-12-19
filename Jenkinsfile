
pipeline {
    agent any

    tools {
        jdk 'java 17'
        maven 'maven 3'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/EBINESH705/SpringBootMavenDemo.git'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }

        stage('Package') {
            steps {
                bat 'mvn package -DskipTests'
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true,
                  testResults: '**/target/surefire-reports/*.xml'
        }
    }
}


//
// pipeline {
//     agent any
//
//     tools {
//        jdk 'java 17'
// maven 'maven 3'
//     }
//
//     stages {
//
//         stage('Checkout') {
//             steps {
//                 git branch: 'main',
//                     url: 'https://github.com/EBINESH705/SpringBootMavenDemo.git'
//             }
//         }
//
//         stage('Build') {
//             steps {
//                 bat 'mvn clean compile'
//             }
//         }
//
//         stage('Test') {
//             steps {
//                 bat 'mvn test'
//             }
//         }
//
//         stage('Package') {
//             steps {
//                 bat 'mvn package -DskipTests'
//             }
//         }
//     }
// }