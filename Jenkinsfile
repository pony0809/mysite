pipeline {
    agent any
    triggers { pollSCM('H/2 * * * *') }
    stages {
        stage('檢查內容') {
            steps { sh 'grep -q "陳惟昱" index.html' }
        }
        stage('打包') {
            steps { sh 'docker build -t mysite:$BUILD_NUMBER .' }
        }
        stage('測試網頁') {
            steps {
                sh 'docker run -d --name mysite-test mysite:$BUILD_NUMBER'
                sh 'sleep 2; docker exec mysite-test curl -fs http://localhost | grep -q "陳惟昱"'
            }
        }
    }
    post {
        always { sh 'docker rm -f mysite-test || true' }
    }
}
