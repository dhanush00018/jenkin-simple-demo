pipline{
    agent any
    stages {

       stages('clone') {
          steps {
              git url:'https://github.com/dhanush00018/jenkin-simple-demo.git',
                  branch:'main'
      }
}
stages('RUN script') {
    stages {
         sh 'chomd +x script.sh'
         sh './script.sh'
         }
     }
  }
}
