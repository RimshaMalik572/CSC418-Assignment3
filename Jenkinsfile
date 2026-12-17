pipeline {
    agent { label 'fa23-bai-034-linux' }

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }

    triggers { pollSCM('H/2 * * * *') }

    stages {
        stage('Checkout') {
            steps {
                deleteDir()
                script {
                    def scmVars = checkout scm
                    env.GITHUB_SHA = scmVars.GIT_COMMIT
                    env.GITHUB_REPOSITORY = scmVars.GIT_URL
                    env.GITHUB_REF_NAME = scmVars.GIT_BRANCH
                    env.GITHUB_RUN_ID = env.BUILD_NUMBER
                }
            }
        }
        stage('Environment Check') {
            steps {
                sh '''
                    echo "Job: $JOB_NAME"
                    echo "Build: $BUILD_NUMBER"
                    echo "Agent: $NODE_NAME"
                    node --version
                '''
            }
        }
        stage('Install Dependencies') {
            steps {
                // Project Node.js ka hai, is liye npm use hota hai
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    sh 'npm install'
                }
            }
        }
        stage('Test') {
            steps {
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    sh '''#!/bin/bash
                        set -eo pipefail
                        rm -f test-results.tap test-report.json
                        touch test-results.tap

                        node server.js > server.log 2>&1 &
                        SERVER_PID=$!
                        trap 'kill $SERVER_PID 2>/dev/null || true' EXIT

                        for i in $(seq 1 15); do
                            curl -fsS http://localhost:3000/ > /dev/null && break
                            sleep 1
                        done
                        curl -fsS http://localhost:3000/ > /dev/null

                        node --test --test-reporter=tap tests/*.test.js | tee test-results.tap
                    '''
                }
            }
        }
        stage('Generate Report') {
            steps {
                sh 'node scripts/create-report.js'
            }
        }
        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'test-report.json, test-results.tap, server.log', allowEmptyArchive: true
            }
        }
        stage('Send Report') {
            steps {
                sh '''
                    curl --fail --show-error --max-time 30 -X POST \
                      -H "Content-Type: application/json" \
                      --data-binary @test-report.json \
                      http://host.docker.internal:5001/report
                '''
            }
        }
    }
}