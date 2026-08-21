pipeline {

    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'mgj',
                    url: 'https://github.com/manugowda208/july26.git'
            }
        }

        stage('Test') {
            steps {
                dir('maven-project') {
                    sh '/usr/share/maven/bin/mvn test'
                }
            }
        }

        stage('Install') {
            steps {
                dir('maven-project') {
                    sh '/usr/share/maven/bin/mvn clean install'
                }
            }
        }

        stage('Approval') {
            steps {
                input message: 'Approve deployment to Tomcat?',
                      ok: 'Deploy'
            }
        }

        stage('Deploy') {
            steps {
                sshagent(['tomcat-ssh']) {
                    sh '''
                        scp -o StrictHostKeyChecking=no \
                        maven-project/target/maven-project-1.0.war \
                        ubuntu@172.31.4.235:/home/ubuntu/demo.war

                        ssh -o StrictHostKeyChecking=no \
                        ubuntu@172.31.4.235 \
                        "sudo mv /home/ubuntu/demo.war /opt/tomcat/webapps/"
                    '''
                }
            }
        }
    }

    post {
    success {
        echo 'Pipeline completed successfully!'
    }

    failure {
        echo 'Pipeline failed!'
    }

    always {
        cleanWs()
    }
}
}
