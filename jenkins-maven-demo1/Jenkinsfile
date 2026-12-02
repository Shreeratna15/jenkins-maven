pipeline {
    agent any

    stages {
        stage('Git Checkout') {
            steps {
                echo 'Code checked out successfully'
            }
        }

        stage('Build') {
            steps {
                dir('jenkins-maven-demo1') {
                    sh 'mvn clean package'
                }
            }
        }

        stage('Test') {
            steps {
                dir('jenkins-maven-demo1') {
                    sh 'mvn test'
                }
            }
        }

        stage('Success') {
            steps {
                echo 'Maven pipeline completed successfully!'
            }
        }
    }
}
