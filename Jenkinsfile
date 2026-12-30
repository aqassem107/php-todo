pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    environment {
        DB_HOST = '172.31.2.184'
        ARTIFACTORY_URL = 'http://172.31.13.109:8082/artifactory'
    }

    stages {
        stage('Initial Cleanup') {
            steps {
                deleteDir()
            }
        }

        stage('Checkout SCM') {
            steps {
                checkout scm
            }
        }

        stage('Prepare Dependencies') {
            steps {
                withCredentials([string(credentialsId: 'todo-db-password', variable: 'DB_PASSWORD')]) {
                    sh '''
                        cp .env.sample .env
                        sed -i "s|^DB_HOST=.*|DB_HOST=$DB_HOST|" .env
                        sed -i "s|^DB_PASSWORD=.*|DB_PASSWORD=$DB_PASSWORD|" .env
                        composer install
                        php artisan migrate --force
                        php artisan db:seed --force
                        php artisan key:generate
                    '''
                }
            }
        }
         stage('Execute Unit Tests') {
             steps {
                sh './vendor/bin/phpunit'
             }
          }
        stage('Code Analysis') {
            steps {
                sh '''
                    mkdir -p build/logs
                    phploc app/ --log-csv build/logs/phploc.csv
                 '''   
            }
        }
         stage('Plot Code Report') {
            steps {
                plot csvFileName: 'plot-loc.csv', group: 'phploc', title: 'Lines of Code', yaxis: 'Lines', style: 'line',
                     csvSeries: [[file: 'build/logs/phploc.csv', inclusionFlag: 'INCLUDE_BY_STRING',
                                  exclusionValues: 'Lines of Code (LOC),Comment Lines of Code (CLOC),Non-Comment Lines of Code (NCLOC),Logical Lines of Code (LLOC)',
                                  url: '']]
            }
        }
                stage('SonarQube Analysis') {
            environment {
                scannerHome = tool 'SonarScanner'
            }
            steps {
                withSonarQubeEnv('sonarqube') {
                    sh '''
                        "$scannerHome/bin/sonar-scanner" \
                          -Dsonar.projectKey=php-todo \
                          -Dsonar.sources=app
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
        stage('Package') {
            steps {
                sh '''
                    zip -qr "php-todo-$BUILD_NUMBER.zip" . \
                    -x '.git/*' '.env' 'build/*' 'tests/*' '.scannerwork/*' 'storage/logs/*'
                 '''   
            }
        }
        stage('Upload to Artifactory') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'artifactory-jenkins',
                        usernameVariable: 'ART_USER', passwordVariable: 'ART_PASS')]) {
                    sh '''
                        curl -fsS -u "$ART_USER:$ART_PASS" \
                        -T "php-todo-$BUILD_NUMBER.zip" \
                        "$ARTIFACTORY_URL/php-todo-local/php-todo/$BUILD_NUMBER/php-todo-$BUILD_NUMBER.zip"
                     '''   
                        }
            }
        }
    }
}
