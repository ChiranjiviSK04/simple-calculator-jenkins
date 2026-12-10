
pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    stages {

        stage('SCM Synchronization') {
            steps {
                echo 'Pulling latest code changes from Git repository...'
                checkout scm
            }
        }

        stage('Static Verification') {
            steps {
                echo 'Checking Maven project layout rules...'
                sh 'mvn validate'
            }
        }

        stage('Compilation & Automated Testing') {
            steps {
                echo 'Compiling and running JUnit tests...'
                sh 'mvn clean package'
            }

            post {
                always {
                    echo 'Publishing Unit Test reports...'
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Static Code Analysis') {
            steps {
                echo 'Running SonarQube code quality analysis...'

                withSonarQubeEnv('SonarQube-Local') {
                    sh '''
                        mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.8.0.7211:sonar \
                        -Dsonar.projectKey=Simple-Calculator \
                        -Dsonar.projectName="Simple Calculator"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed successfully! Build, tests and SonarQube analysis passed.'
        }

        failure {
            echo 'Pipeline failed. Check Console Output for errors.'
        }
    }
}
