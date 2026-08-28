library(
    identifier: 'jenkins-shared-library@main',
    retriever: modernSCM(
        [$class: 'GitSCMSource',
            remote: 'https://gitlab.com/toheebuk/jenkins-shared-library.git',
            credentialsId: 'withsharedtoken']
    )
)

def gv

pipeline {
def gv

pipeline {
    agent any
    tools {
        maven 'maven:3.9'
    }
    stages {
        stage("init") {
            steps {
                script {
                    gv = load "script.groovy"
                }
            }
        }
        stage("build jar") {
            steps {
                script {
                    buildJar()

                }
            }
        }

        stage("build and push image") {
            steps {
                script {
                    buildimage 'toheebuk/demo-app:jma-4.0'
                    dockerLogin()
                    dockerPush 'toheebuk/demo-app:jma-4.0'
                }
            }

        }
    }
}
