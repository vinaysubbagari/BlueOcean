pipeline {
  agent any
  stages {
    stage('Plan') {
      steps {
        echo 'Welcpme'
      }
    }

    stage('Code') {
      steps {
        echo 'App'
      }
    }

    stage('Build') {
      parallel {
        stage('Build') {
          steps {
            echo 'Build code'
          }
        }

        stage('Stage') {
          steps {
            echo 'To stage applicatipon'
          }
        }

        stage('Deploy') {
          steps {
            echo 'To Deploy'
          }
        }

        stage('Relese') {
          steps {
            echo 'Rel App'
          }
        }

        stage('Operate') {
          steps {
            echo 'Operate'
          }
        }

      }
    }

  }
}