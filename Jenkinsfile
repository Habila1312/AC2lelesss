pipeline {
  agent any
  stages {
    stage('Pre-Build') {
      steps {
        echo 'Cleaning workspace'
        sh 'mvn -B -q clean'
      }
    }
    stage('Build & Test') {
      steps {
        echo 'Running tests and verification'
        sh 'mvn -B -q verify'
      }
      post {
        always {
          junit '**/target/surefire-reports/*.xml'
          archiveArtifacts artifacts: 'target/site/jacoco/**', fingerprint: true
        }
      }
    }
    stage('Quality Gate') {
      steps {
        script {
          // read Jacoco report percentage (this is placeholder - in real jenkins you'd parse the xml/html)
          def coverage = 0.0
          // set to 1.0 to simulate passing; replace with parsing logic in your Jenkinsfile
          coverage = sh(script: "grep -oP 'INSTRUCTION.*?([0-9]+\.[0-9]+)%' -m1 target/site/jacoco/index.html || echo 0", returnStdout: true).trim()
          echo "Coverage raw: ${coverage}"
          // In practice parse properly; here we use jacoco:check to fail build if below 70%
        }
      }
    }
    stage('Trigger Image_Docker') {
      when {
        expression { return true } // Controlled by jacoco-maven-plugin check in build; only reached if coverage>=0.70
      }
      steps {
        build job: 'Image_Docker', wait: false
      }
    }
  }
  post {
    always {
      echo 'Pipeline finished'
    }
  }
}
