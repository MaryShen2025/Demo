pipeline {
    agent { label 'win'}
    environment{
        ALIYUN_LINK='crpi-6n2ic4r2v6kp998k.cn-hangzhou.personal.cr.aliyuncs.com'
    }
    tools{
        maven "Maven"
    }
    stages {
        stage('Check out!') {
            steps {
                git url:'https://github.com/MaryShen2025/Demo.git',branch:'main'
            }
        }
        
         stage('Compile') {
            steps {
                dir('Demo'){
                    echo 'Current directory is :${pwd()}'
                    bat 'mvn compile'
                    bat 'mvn package'
                } 
            }
        }
         stage('Build!') {
            steps {
                dir('Demo'){
                    bat 'docker build -t myspringboot:8.0.0 .'
                }
            }
        }
         stage('Push to ACR!') {
            steps {
                withCredentials([usernamePassword(credentialsId:'417f0983-b94b-4844-af63-73228704eff1',passwordVariable:'REGISTRY_PASS',usernameVariable:'REGISTRY_USER')]){
                    bat 'echo %REGISTRY_PASS% | docker login --username %REGISTRY_USER% --password-stdin %ALIYUN_LINK%'
                    bat 'docker tag myspringboot:latest crpi-6n2ic4r2v6kp998k.cn-hangzhou.personal.cr.aliyuncs.com/devops1-mary/spring-boot:3.0.0'
                    bat 'docker push  crpi-6n2ic4r2v6kp998k.cn-hangzhou.personal.cr.aliyuncs.com/devops1-mary/spring-boot:3.0.0'
                    
                }
            }
        }
        
         
    }
}
