pipeline {
    agent any

    stages {
        stage('1. Deteksi Branch 🌿') {
            steps {
                echo "🤖 Satpam Jenkins mendeteksi pergerakan!"
                echo "Ada aktivitas Push / Perubahan di branch: ${env.BRANCH_NAME}"
            }
        }

        stage('2. Testing Sesuai Branch 🧪') {
            steps {
                echo "🤖 Menjalankan testing otomatis khusus untuk branch ${env.BRANCH_NAME}..."
                sh 'sleep 2'
            }
        }
    }

    post {
        always {
            echo "📢 PEMBERITAHUAN: Proses CI/CD untuk branch [${env.BRANCH_NAME}] selesai dengan status: ${currentBuild.currentResult}"
        }
    }
}