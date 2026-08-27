@Library('jenkins-shared-library@main') _

def gv

pipeline {
    agent any
    tools {
        maven 'Maven:3.9'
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

        stage("build image") {
            steps {
                script {
                    buildImage()
                }
            }
        }

        stage("deploy") {
            steps {
                script {
                     deployApp()
                }
            }
        }
    }
}