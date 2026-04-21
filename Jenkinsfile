pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Build') {
            steps {
                echo 'Build stage using Maven to compile and package code'
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo 'Running unit tests using JUnit and integration tests using Postman'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Code analysis using SonarQube'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Security scan using Snyk'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Deploying to staging using AWS EC2'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'Running staging tests using Postman'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'Deploying to production using AWS EC2'
            }
        }
    }
}
