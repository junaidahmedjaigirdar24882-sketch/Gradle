pipeline {
agent any
tools {
gradle 'Gradle'
jdk 'JDK'
}
stages {
stage ('Checkout') {
steps {
git branch: 'master', url: 'https://github.com/junaidahmedjaigirdar24882-sketch/Gradle.git'
}
}
stage ('Build') {
steps {
sh 'gradle build'
}
}
stage ('Test') {
steps {
sh 'gradle test'
}
}
stage ('Run application') {
steps {
sh 'gradle run'
}
}
}
post{
success{
echo 'build and deployment successful'
}
failure{
echo 'build failed'
}
}
}
