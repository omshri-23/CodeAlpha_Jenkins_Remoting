
pipeline {
    agent {
        label 'linux-agent'
    }

    stages {
        stage('Environment Information') {
            steps {
                echo 'Jenkins Remoting Project'

                sh '''
                    echo "Running on Jenkins Agent"
                    echo "Hostname:"
                    hostname

                    echo "Current User:"
                    whoami

                    echo "Working Directory:"
                    pwd

                    echo "Java Version:"
                    java -version
                '''
            }
        }

        stage('Build Verification') {
            steps {
                echo 'Agent execution successful!'
                sh 'echo "Jenkins Controller-Agent communication verified."'
            }
        }
    }

    post {
        success {
            echo 'Build completed successfully!'
        }

        failure {
            echo 'Build failed. Check the console output.'
        }
    }
}
