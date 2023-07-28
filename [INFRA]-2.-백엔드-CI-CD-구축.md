# 0. intro

<img width="1121" alt="image" src="https://github.com/woowacourse-teams/2023-fun-eat/assets/91522259/6d07a3f2-fb0c-47a9-af27-d6daf6dae3e3">

앞서 구축한 infra 서버를 바탕으로 본격적으로 ci/cd 구축을 시작하자.

Jenkins에서 하나의 ci/cd를 구축하기 위해서는 하나의 아이템(item)을 생성해야 한다.

하나의 jenkins 서버에는 여러개의 item을 만들 수 있고, 각각의 item은 설정에 따라 다르게 동작한다.

펀잇은 jenkins의 item을 만들기 위해 `Pipeline`방식을 사용했다.
> pipeline : script파일에 코드를 작성해 item을 관리할 수 있다. 

# 1. item 생성
jenkins에 접속해 '새로운 item'을 클릭한다.

<img width="1158" alt="image" src="https://github.com/woowacourse-teams/2023-fun-eat/assets/91522259/5106d723-af25-4ad7-82bb-adbbda4218fb">

item 이름을 지정해주고 pipeline 방식을 선택한다.

<img width="1086" alt="image" src="https://github.com/woowacourse-teams/2023-fun-eat/assets/91522259/1a807a7c-04b1-4f8c-8eee-4547e44b11e6">

item을 생성하면 자동으로 설정 페이지로 이동한다.

스크롤을 쭉 내려서 pipeline 파트를 보자.

# 2. script 작성

<img width="952" alt="image" src="https://github.com/woowacourse-teams/2023-fun-eat/assets/91522259/9a944dc6-2f5d-4950-a235-e6e972b13a48">

이곳에서 pipeline의 script를 작성할 수 있다.

일단 전체 ci/cd script는 다음과 같다.
```
pipeline {
    agent any
    tools {
        gradle 'gradle'
    }
    stages {
        stage('Git Clone') {
            steps {
                git branch: 'develop', url: {git url}
            }
        }
        stage('Build') {
            steps {
                dir("./backend") {
                    sh "./gradlew clean build"
                }
            }
        }
        stage('Deploy') {
            steps {
                sshagent(credentials: ['aws-key']) {
                    sh '''
                        ls
                        pwd
                        ssh -o StrictHostKeyChecking=no ubuntu@{개발서버ip} uptime
                        scp /var/jenkins_home/workspace/funeat-dev/backend/build/libs/funeat-0.0.1-SNAPSHOT.jar ubuntu@{개발서버ip}:/home/ubuntu/funeat
                        ssh -t ubuntu@{개발서버ip} ./deploy.sh
                    '''
                }
            }
        }
    }
}
```

각 stage 별로 살펴보자.
- Git Clone
```
        stage('Git Clone') {
            steps {
                git branch: 'develop', url: {git url}
            }
        }
```
Git에 올라가있는 프로젝트의 `develop` 브랜치를 clone한다.

- Build
```
        stage('Build') {
            steps {
                dir("./backend") {
                    sh "./gradlew clean build"
                }
            }
        }
```
clone한 프로젝트의 `backend` 디렉터리로 이동 후 프로젝트를 빌드한다.

여기까지 하면 CI 구축은 끝이난다!

- Deploy
```
        stage('Deploy') {
            steps {
                sshagent(credentials: ['aws-key']) {
                    sh '''
                        ls
                        pwd
                        ssh -o StrictHostKeyChecking=no ubuntu@{개발서버ip} uptime
                        scp /var/jenkins_home/workspace/funeat-dev/backend/build/libs/funeat-0.0.1-SNAPSHOT.jar ubuntu@{개발서버ip}:/home/ubuntu/funeat
                        ssh -t ubuntu@{개발서버ip} ./deploy.sh
                    '''
                }
            }
        }
```


# 3. AWS 접속 설정



