@Library('jenkins-shared-library@main') _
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
