pipeline{
  agent any
  environment{
    REGISTRY="localhost:5000"
    IMAGE_NAME="student-demo-app"
  }
  stages{
    stage('1. checkout code'){
      steps{
        checkout scm
      }
    }

    stage('2.application build and test'){
      steps{
        echo "Verifying python syntax..."
        bat '"C:\\Users\\manasvi\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m py_compile app.py'
      }
    }

    stage('3.docker build and tageed'){
      steps{
        echo "Building image tagged...."
        bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
      }
    }

    stage('4. push image'){
      steps{
        echo "pushing image to local registry"
        bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
        bat "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
      }
    }
  }
  post{
    success{
      echo "pipeline successed! Image docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is added to local registry"
    }
  }
}
