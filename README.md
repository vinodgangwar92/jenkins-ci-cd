# Jenkins CI/CD Project

This project demonstrates a basic CI/CD pipeline using Jenkins.

## Tools Used
- Jenkins
- Git
- Docker

## Pipeline Steps
1. Pull code from GitHub
2. Build application
3. Run container using Docker

## Jenkins Pipeline Example

pipeline {
    agent any
    stages {
        stage('Clone Repo') {
            steps {
                git 'https://github.com/your-repo.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-app .'
            }
        }
        stage('Run Container') {
            steps {
                sh 'docker run -d -p 8080:80 my-app'
            }
        }
    }
}

## Learning Outcome
- Understood CI/CD pipeline
- Learned Jenkins basics
- Integrated Docker with Jenkins
