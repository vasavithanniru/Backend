pipeline {
 agent any

 tools {
 maven 'Maven-3.9.0'
 jdk 'JDK-17'
 }

 environment {
 APP_NAME = "java-app"
 DEV_SERVER = "54.209.65.42"
 PROD_SERVER = "52.7.172.146"
 //ARTIFACT_REPO = "http://nexus.company.com/repository/maven-releases/"
 }

 options {
 disableConcurrentBuilds()
 timestamps()
 }

 stages {

 stage('Checkout') {
 steps {
 checkout scm
 }
 }

 stage('Build') {
 steps {
 sh 'mvn clean compile'
 }
 }

 stage('Unit Tests') {
 steps {
 sh 'mvn test'
 }
 }

 stage('Code Quality - SonarQube') {
 when {
 branch 'develop'
 }
 steps {
 sh 'mvn sonar:sonar'
 }
 }

 stage('Package') {
 steps {
 sh 'mvn clean package -DskipTests'
 }
 }

 stage('Publish Artifact') {
 when {
 anyOf {
 branch 'develop'
 branch 'main'
 }
 }
 steps {
 sh 'mvn deploy -DskipTests'
 }
 }

 stage('Deploy to Dev') {
 when {
 branch 'develop'
 }
 steps {
 sh """
 scp target/*.jar user@${DEV_SERVER}:/opt/apps/${APP_NAME}.jar
 ssh user@${DEV_SERVER} 'systemctl restart ${APP_NAME}'
 """
 }
 }

 stage('Deploy to Production') {
 when {
 branch 'main'
 }
 steps {
 input message: "Approve Production Deployment?", ok: "Deploy"

 sh """
 scp target/*.jar user@${PROD_SERVER}:/opt/apps/${APP_NAME}.jar
 ssh user@${PROD_SERVER} 'systemctl restart ${APP_NAME}'
 """
 }
 }
 }

 post {
 success {
 echo "Pipeline executed successfully!"
 }
 failure {
 echo "Pipeline failed!"
 }
 always {
 cleanWs()
 }
 }
 }