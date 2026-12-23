pipeline{
  agent { label 'slave01' }

  environment {
    IMAGE_NAME = "myapp"
    IMAGE_TAG = "${BUILD_NUMBER}
    CONTAINER_NAME = "myapp-container"
    ANSIBLE_SSH_ID = "ubuntusshkey"
  }
    stages {
      stage('checkout') {
        steps {
          checkout scm
        }
      } 
      stage ('deploy via ansible plugin') {
        steps {
          ansiblePlaybook(
               playbook: 'ansidocker-23-12-26/deploy.yaml',
               inventory: 'ansidocker-23-12-26/hosts.ini',
               credentialsId: '${ANSIBLE_SSH_ID}',
               extras: """
                  ---extra-vars
  '{"image_name":"${IMAGE_NAME}","image_tag":"${IMAGE_TAG}","container_name":"${container_NAME}"}'
                """,
                colorized: true,
                disableHostkeyChecking: true
          )
        }
      }
    }
}
