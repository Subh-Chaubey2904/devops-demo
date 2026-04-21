pipeline {
  agent any
  stages {
    stage('Clone') {
      steps {
        git 'https://github.com/Subh-Chaubey2904/devops-demo'
      }
    }

    stage('Build') {
      steps {
        bat 'pip install pytest'
      }
    }

    stage('Test') {
      steps {
        bat 'pytest'
      }
    }

  }
}