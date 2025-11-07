
pipeline {
    agent any

    tools {
        maven 'LocalMaven'    // Use the Maven tool configured in Jenkins
        jdk 'Java17'      // Adjust to the JDK name configured in Jenkins
    }

    stages {
        stage('Checkout') {
            steps {
                // Pull code from GitHub
                git branch: 'main', url: 'https://github.com/samuvelgokul/java-standalone-application-main.git'
            }
        }

        stage('Build') {
            steps {
                // Compile and package the Java project
                bat 'mvn clean install'
            }
        }

        stage('Test') {
            steps {
                // Run unit tests
                bat 'mvn test'
            }
            post {
                always {
                    // Publish JUnit test results
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }
    }

    post {
        success {
            echo 'Build and tests completed successfully!'
        }
        failure {
            echo 'Build failed. Check logs for details.'
        }
    }
}
