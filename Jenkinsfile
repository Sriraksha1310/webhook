pipeline{
  agent any
    stages{
      stage("Checkout"){
        steps{
          checkout scm
        }
      }
      stage("build"){
        steps{
          echo "checking python application"
          bat "python -m py_complie app.py"
        }
      }
      stage("test"){
        steps{
          echo "auomated test"
          bat "python -m unittest app"
        }
      }
      stage("run"){
        steps{
          bat "python app.py"
        }
      }
    }
posts{
  success{
    echo "ci pipeline successful"
  }
  failure{
    echo "ci pipeline failure"
  }
}
}
