pipeline {
    agent any
    triggers { pollSCM('H/2 * * * *') }
    stages {
        stage('檢查檔案') {
            steps { sh 'test -s index.html && test -s Dockerfile' }
        }
        stage('檢查內容') {
            steps { sh 'grep -q "陳惟昱" index.html' }
        }
    }
}
