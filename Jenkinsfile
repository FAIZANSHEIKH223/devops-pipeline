pipeline {

    agent any

    stages {

        stage('Checkout Application Repo') {

            steps {

                dir('app') {

                    git branch: 'main',
                    url: 'https://github.com/YOUR_USER/python-flask-app.git'
                }
            }
        }

        stage('Checkout DevOps Repo') {

            steps {

                dir('devops') {

                    git branch: 'main',
                    url: 'https://github.com/YOUR_USER/devops-pipeline.git'
                }
            }
        }

        stage('Install Dependencies') {

            steps {

                sh '''
                pip3 install -r app/requirements.txt
                '''
            }
        }

        stage('Flake8 Check') {

            steps {

                sh '''
                flake8 app \
                --format=html \
                --htmldir=flake8-report
                '''
            }
        }

        stage('Pylint Check') {

            steps {

                sh '''
                pylint app/app.py \
                > pylint-report.txt
                '''
            }
        }

        stage('Deploy') {

            steps {

                sh '''
                chmod +x devops/scripts/deploy.sh
                ./devops/scripts/deploy.sh
                '''
            }
        }
    }

    post {

        always {

            ppublishHTML(target: [
                allowMissing: true,
                alwaysLinkToLastBuild: true,
                keepAll: true,
                reportDir: '.',
                reportFiles: 'flake8-report.html',
                reportName: 'Flake8 Report'
            ])

            archiveArtifacts artifacts: 'pylint-report.txt'
        }
    }
}
