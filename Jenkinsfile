pipeline {
    agent any                                      // run on the Jenkins controller itself (no separate agents set up)

    stages {
        stage('Checkout') {
            steps {
                checkout scm                        // pulls the exact commit that triggered this build
            }
        }

        stage('Deploy to VM via Ansible') {
            steps {
                dir('ansible') {                    // run from inside the ansible/ folder, same as manual runs
                    sh '''
                        ansible-playbook playbook.yml -e ansible_ssh_private_key_file=/jenkins-keys/vagrant_key
                    '''
                    // overrides the inventory's default key path with the one mounted into this container
                }
            }
        }

        stage('Verify deployment') {
            steps {
                sh 'curl -sf http://192.168.121.50:8000/health'
                // -f makes curl exit non-zero on HTTP errors, so a broken deploy fails the build, not just this stage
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
