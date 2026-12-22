pipeline {
    agent any

    stages {
        stage('Build & Test') {
            steps {
                checkout scm
                sh 'mvn -q clean verify'
            }
        }
        stage('Deploy with Ansible') {
            steps {
                sshagent(credentials: ['deploy-ssh-key']) {
                    sh "ansible-playbook -i inventory.ini deploy.yml -e app_version=${env.BUILD_NUMBER} -e artifact_path=target/app.jar"
                }
            }
        }
    }

    post {
        success { echo "Deployed build ${env.BUILD_NUMBER}" }
        failure { echo 'Deploy failed - previous version still live (symlink not flipped).' }
    }
}
