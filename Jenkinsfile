pipeline {
    agent any
    stages {
        stage('Inicio') {
            steps {
                slackSend(
                    channel: 'general-jenkins-bot',
                    message: "🚀 *Inicio del Pipeline*\nProyecto: ${env.JOB_NAME}\nFecha: ${new Date().format('dd/MM/yyyy HH:mm')}"
                )
                echo 'Pipeline iniciado...'
            }
        }
        stage('Build') {
            steps {
                echo 'Construyendo...'
            }
        }
        stage('Test') {
            steps {
                echo 'Ejecutando pruebas...'
                error('Simulando error para prueba')
            }
        }
    }
    post {
        success {
            slackSend(
                channel: 'general-jenkins-bot',
                message: "✅ *Build Exitoso*\nProyecto: ${env.JOB_NAME}\nBuild: #${env.BUILD_NUMBER}\nFecha: ${new Date().format('dd/MM/yyyy HH:mm')}"
            )
        }
        failure {
            slackSend(
                channel: 'general-jenkins-bot',
                message: "❌ *Build Fallido*\nProyecto: ${env.JOB_NAME}\nBuild: #${env.BUILD_NUMBER}\nFecha: ${new Date().format('dd/MM/yyyy HH:mm')}"
            )
        }
    }
}
