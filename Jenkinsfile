node {

    stage('Build') {
        git branch: 'main',
            url: 'https://github.com/YOUR_USERNAME/ScriptedDemo.git'

        sh 'javac Hello.java'
    }

    stage('Test') {
        sh 'java Hello'

        echo 'Testing completed successfully'
    }

    stage('Deploy') {
        echo 'Application deployed successfully'
    }

}
