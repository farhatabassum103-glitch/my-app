pipeline {
    agent any
    stages {
        stage('Build') {
            steps { sh 'docker build -t myapp .' }
        }
        stage('Test') {
            steps { sh 'docker run --rm myapp grep Hello /usr/share/nginx/html/index.html' }
        }
        stage('Deploy') {
            steps {
                sh 'docker rm -f myapp || true'
                sh 'docker run -d --name myapp -p 8082:80 myapp'
            }
        }
    }
}
