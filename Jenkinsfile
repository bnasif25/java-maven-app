@Library('my-cookbook') _

pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        IMAGE_NAME = 'java-maven-app'
        NEXUS_REGISTRY = '10.211.55.7:8082'
    }

    stages {
        stage('Increment Version') {
            when {
                not {
                    changelog '^CI: version bump.*'
                }
            }
            steps {
                script {
                    echo "🔢 Bumping version..."
                    sh '''
                        mvn build-helper:parse-version versions:set \
                        -DnewVersion=\\${parsedVersion.majorVersion}.\\${parsedVersion.minorVersion}.\\${parsedVersion.nextIncrementalVersion} \
                        versions:commit
                    '''

                    def pom = readFile('pom.xml')
                    def matcher = pom =~ '<version>(.+)</version>'
                    def version = matcher[0][1]
                    env.VERSION = version

                    echo "📌 New version: ${version}"
                }
            }
        }
        stage('Build JAR') {
            when {
                not {
                    changelog '^CI: version bump.*'
                }
            }
            steps {
                buildJar()
            }
        }
        stage('Build Image') {
            when {
                not {
                    changelog '^CI: version bump.*'
                }
            }
            steps {
                buildImage(env.IMAGE_NAME, env.VERSION)
            }
        }
        stage('Push to Nexus') {
            when {
                not {
                    changelog '^CI: version bump.*'
                }
            }
            steps {
                pushToNexus(env.NEXUS_REGISTRY, env.IMAGE_NAME, env.VERSION)
            }
        }
        stage('Commit Version to Git') {
            when {
                not {
                    changelog '^CI: version bump.*'
                }
            }
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: 'gitlab', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                        sh '''
                            git config user.email "jenkins@example.com"
                            git config user.name "jenkins"
                            git remote set-url origin https://gitlab.com/bnasif25/java-maven-app.git
                            git config credential.helper "!f() { echo 'username=${USER}'; echo 'password=${PASS}'; }; f"
                            git add pom.xml
                            git commit -m "CI: version bump"
                            git push origin HEAD:jenkins-jobs
                        '''
                    }
                }
            }
        }
        stage('Deploy to Kubernetes') {
            when {
                not {
                    changelog '^CI: version bump.*'
                }
            }
            steps {
                script {
                    echo "☸️ Deploying ${env.IMAGE_NAME}:${env.VERSION} to Kubernetes..."
                    sh "sed -i 's|IMAGE_PLACEHOLDER|${env.NEXUS_REGISTRY}/${env.IMAGE_NAME}:${env.VERSION}|g' k8s/deployment.yaml"
                    sh "kubectl apply -f k8s/"
                    sh "kubectl rollout status deployment/java-maven-app --timeout=120s"
                }
            }
        }
        stage('Verify') {
            when {
                not {
                    changelog '^CI: version bump.*'
                }
            }
            steps {
                sh 'kubectl get pods,svc'
                sh 'sleep 20 && curl -s localhost:30080 || true'
            }
        }
    }
}
