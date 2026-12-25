
pipeline {
    agent any

    tools {
        maven "maven"
    }

    stages {

        stage("SCM Checkout") {
            steps {
                checkout scmGit(
                    branches: [[name: '*/main']],
                    extensions: [],
                    userRemoteConfigs: [[
                        url: 'https://github.com/syadavalli78/jenkins-second-demo-declarative-approach.git'
                    ]]
                )
            }
        }

        stage("Build Process") {
            steps {
                script {
                    bat 'mvn -version'
                    bat 'mvn clean install'
                }
            }
        }

        stage("Deploy WAR") {
            steps {
                echo 'Deploying WAR to Tomcat'

                deploy(
                    adapters: [
                        tomcat9(
                            alternativeDeploymentContext: '',
                            credentialsId: 'tomcat-pwd',
                            path: '',
                            url: 'http://localhost:9090/'
                        )
                    ],
                    contextPath: 'Jenkins-second-demo-declarative-approach',
                    war: '**/*.war'
                )
            }
        }

        stage("Email Notification") {
            steps {
                echo 'Email notification configured in post action'
            }
        }
    }

    post {

        success {
            emailext(
                attachLog: true,
                body: """
                    <html>
                    <body>
                        <h3>Jenkins Pipeline Status</h3>

                        <p>Build Status: SUCCESS</p>
                        <p>Job Name: ${env.JOB_NAME}</p>
                        <p>Build Number: ${env.BUILD_NUMBER}</p>
                        <p>Build URL:
                            <a href="${env.BUILD_URL}">
                                View Build
                            </a>
                        </p>

                        <p>WAR deployment completed successfully.</p>
                    </body>
                    </html>
                """,
                mimeType: 'text/html',
                replyTo: 'syadavalli4java@gmail.com',
                subject: "SUCCESS: ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}",
                to: 'syadavalli4java@gmail.com'
            )
        }

        failure {
            emailext(
                attachLog: true,
                body: """
                    <html>
                    <body>
                        <h3>Jenkins Pipeline Status</h3>

                        <p>Build Status: FAILURE</p>
                        <p>Job Name: ${env.JOB_NAME}</p>
                        <p>Build Number: ${env.BUILD_NUMBER}</p>
                        <p>Build URL:
                            <a href="${env.BUILD_URL}">
                                View Build
                            </a>
                        </p>

                        <p>Please check the Jenkins console output.</p>
                    </body>
                    </html>
                """,
                mimeType: 'text/html',
                replyTo: 'syadavalli4java@gmail.com',
                subject: "FAILURE: ${env.JOB_NAME} - Build #${env.BUILD_NUMBER}",
                to: 'syadavalli4java@gmail.com'
            )
        }
    }
}
