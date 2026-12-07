pipeline {
    agent any

    environment {
        NAME = "Jenkins"
        JAVA_OPTS = "-Xms128m -Xmx512m"
    }

    stages {

        stage('display the machine name') {
            steps {
                script {
                    env.MACHINE = sh(
                        script: 'uname -n',
                        returnStdout: true
                    ).trim()
                }
                echo "Machine name: ${env.MACHINE}"
            }
        }

        stage('Compiling') {
            environment {
                AUTHOR = 'Apasoft'
            }

            steps {
                echo "Compiling the code"
                sh 'javac Param.java'
                echo "The author is ${AUTHOR}"
            }
        }

        stage('Execute') {
            steps {
                echo "Execute the program with a parameter"
                sh "java Param ${NAME}"
            }
        }

        stage('display the machine name again') {
            steps {
                echo "And here I display the name of the machine"
                sh 'javac Machine.java'
                sh "java Machine ${env.MACHINE}"
            }
        }
    }
}