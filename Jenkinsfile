pipeline {
	agent any
	tools {
		maven 'maven'
	}
	stages {
		stage('Checkout') {
			steps {
				git branch: 'main', url: 'https://github.com/hemanth3007/mvn.git'
			}
		}
		stage('Compile') {
			steps {
				sh 'mvn compile'
			}
		}
		stage('Test') {
			steps {
				sh 'mvn test'
			}
		}
		stage('Run application') {
			steps {
				sh 'java -jar target/mvnProj-1.0-SNAPSHOT.jar'
			}
		}
	}
	post {
		success {
			echo 'Build successful'
		}
		failure {
			echo 'Build failure'
		}
	}
}
