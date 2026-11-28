pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/gosavi5560/sparkjava-war.git'
            }
        }

        stage('Verify Java and Maven') {
            steps {
                sh '''
                    export JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto.x86_64
                    export PATH=$JAVA_HOME/bin:/opt/maven/bin:$PATH

                    java -version
                    mvn -version
                '''
            }
        }

        stage('Maven Build') {
            steps {
                sh '''
                    export JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto.x86_64
                    export PATH=$JAVA_HOME/bin:/opt/maven/bin:$PATH

                    mvn -B clean package
                '''
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'target/*.war',
                    allowEmptyArchive: false
            }
        }
    }
