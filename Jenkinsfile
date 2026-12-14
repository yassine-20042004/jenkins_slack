pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    options {
        timeout(time: 15, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        SLACK_CHANNEL = '#jenkins-builds'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.GIT_COMMIT_MSG = sh(
                        script: 'git log -1 --pretty=%s',
                        returnStdout: true
                    ).trim()
                    env.GIT_AUTHOR = sh(
                        script: 'git log -1 --pretty=%an',
                        returnStdout: true
                    ).trim()
                    env.GIT_SHORT_SHA = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()
                }
            }
        }

        stage('Notify Slack - Start') {
            steps {
                slackSend(
                    channel: env.SLACK_CHANNEL,
                    color: 'warning',
                    failOnError: false,
                    message: """🚀 *Nouveau build démarré*
*Job:* ${env.JOB_NAME}
*Branche:* ${env.BRANCH_NAME}
*Build:* #${env.BUILD_NUMBER}
*Commit:* ${env.GIT_COMMIT_MSG} (${env.GIT_SHORT_SHA})
*Auteur:* ${env.GIT_AUTHOR}"""
                )
            }
        }

        stage('Build & Test') {
            steps {
                sh 'mvn -B clean verify'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'mvn -B sonar:sonar -Dsonar.projectKey=mon-projet-slack -Dsonar.projectName=mon-projet-slack'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }

    post {
        success {
            script {
                slackSend(
                    channel: env.SLACK_CHANNEL,
                    color: 'good',
                    failOnError: false,
                    message: """✅ *Build réussi*
*Job:* ${env.JOB_NAME}
*Branche:* ${env.BRANCH_NAME}
*Build:* #${env.BUILD_NUMBER}
*Commit:* ${env.GIT_COMMIT_MSG} (${env.GIT_SHORT_SHA})
*SonarQube:* http://localhost:9000/dashboard?id=mon-projet-slack
*Console:* ${env.BUILD_URL}"""
                )
            }
        }

        failure {
            script {
                slackSend(
                    channel: env.SLACK_CHANNEL,
                    color: 'danger',
                    failOnError: false,
                    message: """❌ *Build échoué*
*Job:* ${env.JOB_NAME}
*Branche:* ${env.BRANCH_NAME}
*Build:* #${env.BUILD_NUMBER}
*Commit:* ${env.GIT_COMMIT_MSG} (${env.GIT_SHORT_SHA})
*SonarQube:* http://localhost:9000/dashboard?id=mon-projet-slack
*Console:* ${env.BUILD_URL}console"""
                )
            }
        }
    }
}
