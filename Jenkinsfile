@Library('jenkins-shared-library@main') _

pipeline {
    agent any

    tools {
        maven 'maven:3.9'
    }

    stages {

        stage("init") {
            steps {
                echo "Pipeline started"
            }
        }

        stage("build jar") {
            steps {
                buildApp()
            }
        }

        stage("build image") {
            steps {
                buildImage()
            }
        }
    }
}