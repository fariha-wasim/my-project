pipeline {
    agent any

    stages {

        stage('Read YAML') {
            steps {
                script {
                    def config = readYaml file: 'config.yaml'

                    echo "App Name: ${config.app.name}"
                    echo "Version: ${config.app.version}"
                    echo "Environment: ${config.app.environment}"
                    echo "Server Port: ${config.server.port}"
                }
            }
        }

    }
}
