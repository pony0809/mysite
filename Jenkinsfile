pipeline {
    agent any
    triggers { pollSCM('H/2 * * * *') }
    stages {
        stage('檢查內容') {
            steps { sh 'grep -q "陳惟昱" index.html' }
        }
        stage('打包') {
            steps { sh 'docker build --provenance=false --sbom=false -t mysite:$BUILD_NUMBER .' }
        }
        stage('測試網頁') {
            steps {
                sh 'docker run -d --name mysite-test mysite:$BUILD_NUMBER'
                sh 'sleep 2; docker exec mysite-test curl -fs http://localhost | grep -q "陳惟昱"'
            }
        }
        stage('上傳') {
            environment { IMAGE = 'ghcr.io/pony0809/mysite' }
            steps {
                withCredentials([usernamePassword(credentialsId: 'ghcr', usernameVariable: 'U', passwordVariable: 'P')]) {
                    sh 'echo "$P" | docker login ghcr.io -u "$U" --password-stdin'
                }
                sh '''
                    docker tag mysite:$BUILD_NUMBER $IMAGE:$BUILD_NUMBER
                    docker tag mysite:$BUILD_NUMBER $IMAGE:latest
                    docker push $IMAGE:$BUILD_NUMBER
                    docker push $IMAGE:latest
                    docker logout ghcr.io
                '''
            }
        }
    }
    post {
        always { sh 'docker rm -f mysite-test || true' }
    }
}
