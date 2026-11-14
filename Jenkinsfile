@Library("shared") _
pipeline{
    agent {label "Anirudh"}
    stages{
        stage("git pull"){
            steps{
                pull()
            }
        }
        stage("image_build"){
            steps{
                image_build()
            }
        }
        stage("image_push"){
            steps{
                    login("node","1.0")
            }
        }
        stage("deploy"){
            steps{
                deploy()
            }
        }
    }
}
