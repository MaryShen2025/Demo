pipeline{
    agent none
    stages{
        stage('window'){
            agent {label 'win'}
            tools {
                maven 'Maven'
                jdk 'JDK17'
            }
            steps{
                bat 'echo window'
                git url:"https://github.com/MaryShen2025/Demo.git",
                    branch:"main",
                    credentialsId:"1e78b6ee-2dcd-4228-b2f7-8f1eb5bc267b"
                dir('demo'){
                    bat 'mvn clean package -DskipTests'
                }
            }
        }
        stage('linux'){
            agent {label 'build001'}
            tools {
                maven 'Maven'
                jdk 'JDK17'
            }
            steps{
                sh 'pwd'
                git url:"https://github.com/MaryShen2025/Demo.git",
                    branch:"main",
                    credentialsId:"1e78b6ee-2dcd-4228-b2f7-8f1eb5bc267b"
                sh 'pwd'
                sh 'ls -la'
                dir('demo'){
                    sh 'echo Linux'
                    sh 'ls -la'
                    sh 'mvn clean package -DskipTests'
                }
            }
        }
    }
}
