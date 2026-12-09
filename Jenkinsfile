pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Checkout log-triage-agent source') {
            steps {
                sh 'rm -rf log-triage-agent'
                // shallow clone: CI only needs the latest code, not full history
                sh 'git clone --depth 1 https://github.com/kibernomnom/log-triage-agent.git'
            }
        }

        stage('Deploy to VM via Ansible') {
            steps {
                dir('ansible') {
                    sh '''
                        ansible-playbook playbook.yml \
                          -e ansible_ssh_private_key_file=/jenkins-keys/vagrant_key \
                          -e triage_agent_src=${WORKSPACE}/log-triage-agent/
                    '''
                    // WORKSPACE is a Jenkins built-in env var pointing at this job's checkout root
                }
            }
        }

        stage('Verify deployment') {
            steps {
                sh 'curl -sf http://192.168.121.50:8000/health'
            }
        }
    }

    post {
        success {
            echo 'Deployment succeeded.'
        }
        failure {
            echo 'Deployment failed — check the Ansible output above for details.'
        }
    }
}
