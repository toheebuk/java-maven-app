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
        stage("increment version") {
            steps {
                script{
                    echo
                    'incrementing app version...'
                    sh 'mvn build-helper:parse-version versions:set \
                        -DnewVersion=\\\${parsedVersion.majorVersion}.\\\${parsedVersion.minorVersion}.\\\${parsedVersion.IncrementalVersion} \
                        versions:commit'
                    def matcher = readFile('pom.xml') =~ '<version>(.+)</version>'
                    def version = matcher = [0][1]
                    env.IMAGE_NAME = "$version-$BUILD_NUMBER"
                }
            }
        }

        stage("build app") {
            steps {
                script {
                    echo 'building the image'
                    sh 'mvn clean package'
                }
            }
        }

        stage ("build image") {
            steps {
                script {
                    echo 'building image'
                    withCredentials([usernamePassword(credentialsId: 'docker-credentials', passwordVariable: 'PASSWORD', usernameVariable: 'USERNAME')])
                    sh "docker build -t toheebuk/demo-app:${IMAGE_NAME}"
                        sh 'echo "$PASSWORD" | docker login -u "$USERNAME" --password-stdin'
                        sh "docker push toheebuk/demo-app:${IMAGE_NAME}"



                    }

                }
            }
        }
    }



