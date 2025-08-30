node {
    try {
        // Environment variables
        def DOCKER_IMAGE = "webapp"
        def DOCKER_TAG = "${env.BUILD_NUMBER}"
        
        stage('Checkout') {
            checkout scm
        }

        stage('Build') {
            dir('project2') {
                sh 'mvn clean install -DskipTests'
            }
        }

        stage('Docker Build') {
            dir('project2') {
                sh "docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} ."
            }
        }

        stage('Docker Run') {
            // Stop and remove any existing container
            sh "docker stop ${DOCKER_IMAGE} || true"
            sh "docker rm ${DOCKER_IMAGE} || true"
            
            // Run new container
            sh "docker run -d --name ${DOCKER_IMAGE} -p 8000:8000 ${DOCKER_IMAGE}:${DOCKER_TAG}"
        }

        stage('Test') {
            // Wait for application to start
            sleep 10
            
            // Test the application
            sh "curl -f http://localhost:8000/hello || exit 1"
            echo "Application is running successfully!"
        }
        
        currentBuild.result = 'SUCCESS'
    } catch (Exception e) {
        currentBuild.result = 'FAILURE'
        throw e
    } finally {
        stage('Cleanup') {
            echo 'Pipeline completed. Cleaning up...'
            sh "docker stop ${DOCKER_IMAGE} || true"
            sh "docker rm ${DOCKER_IMAGE} || true"
            
            if (currentBuild.result == 'SUCCESS') {
                echo 'Pipeline succeeded!'
            } else {
                echo 'Pipeline failed!'
            }
        }
    }
}
