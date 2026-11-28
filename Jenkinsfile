pipeline {
    agent { label 'windows-java21-agent' }

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    // Задание части 2: выбор режима тестирования
    parameters {
        choice(name: 'TEST_MODE', choices: ['FULL', 'UNIT_ONLY'],
               description: 'FULL: unit + integration; UNIT_ONLY: только unit')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Toolchain') {
            steps {
                bat 'java -version'
                bat 'mvn -version'
                bat 'git --version'
            }
        }

        // Задание части 1: статический анализ
        stage('Static Analysis') {
            steps {
                bat 'mvn -B -ntp clean checkstyle:check'
            }
            post {
                // сохраняем отчёт сразу: следующий clean удалит target
                always {
                    archiveArtifacts artifacts: 'target/checkstyle-result.xml',
                                     allowEmptyArchive: true
                }
            }
        }

        stage('Build and Test') {
            steps {
                script {
                    // при самом первом запуске параметр может быть ещё не создан
                    def mode = params.TEST_MODE ?: 'FULL'
                    echo "Режим тестирования: ${mode}"
                    if (mode == 'UNIT_ONLY') {
                        bat 'mvn -B -ntp clean test'
                    } else {
                        bat 'mvn -B -ntp clean verify'
                    }
                }
            }
        }

        stage('Generate Reports') {
            steps {
                bat 'mvn -B -ntp surefire-report:report-only'
                bat 'mvn -B -ntp jacoco:report'
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true,
                  testResults: 'target/surefire-reports/TEST-*.xml,target/failsafe-reports/TEST-*.xml'
            archiveArtifacts artifacts: 'target/surefire-reports/**,target/failsafe-reports/**,target/site/**',
                             allowEmptyArchive: true
        }
        success {
            script {
                // в UNIT_ONLY фаза package не выполняется, поэтому JAR нет
                if ((params.TEST_MODE ?: 'FULL') == 'FULL') {
                    archiveArtifacts artifacts: 'target/task-manager-cicd-1.0.0.jar', fingerprint: true
                }
            }
        }
        failure {
            echo 'Pipeline завершился с ошибкой. Изучите Console Output и отчёты.'
        }
        unstable {
            echo 'UNSTABLE: проверьте результаты тестирования.'
        }
    }
}
