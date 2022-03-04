# 브랜치 테스트 방법
```
pytest -sv --cov ./main --cov-report html --cov-branch
```

# Jenkins Test Coverage 자동화 방법
ex) clue-connect
```
node {
    image_name = 'mdwalks_clue_connect_test' // docker 이미지 이름
    project_name = 'clue-connect' // github project name
    cfg_name = 'clue_connect' // cfg 등에서 사용하는 스네이크 케이스 프로젝트 이름
    dockerfile_name = 'Dockerfile_clue_connect'// dockerfile 이름
    try {
        checkout() // git checkout & git clone
        prepare_required_files() // config 파일들을 프로젝트 디렉토리로 이동
        build() // docker 이미지 build
        test() // docker 내에서 Test Coverage 측정
        copy() // Test Coverage report를 40 서버로 전송
    } catch(env) {
        throw env
    }
}

def image_name
def docker_image
def project_name
def cfg_name
def dockerfile_name

def checkout() {
    stage('Checkout') {
        sh """mkdir -p $project_name"""
        withFolderProperties{
            dir("""$project_name""") {
                git branch: 'develop',
                credentialsId: '386df9a7-e641-4f20-ae1d-80476431c42a',
                url: """https://github.com/linewalks/$project_name"""
            }
        }
    }
}

def prepare_required_files() { // 이 부분은 프로젝트마다 필요한 config 파일들이 다르므로 프로젝트마다 수정 필요
    stage('Prepare required files') {
        configFileProvider([
            configFile(fileId: """${cfg_name}_develop.cfg""", targetLocation: """./${project_name}/main/${cfg_name}.cfg"""),
            configFile(fileId: """$dockerfile_name""", targetLocation: """./$dockerfile_name"""),
            configFile(fileId: 'docker-compose.yml', targetLocation: """./docker-compose.${project_name}.yml"""),
            configFile(fileId: 'pytest.ini', targetLocation: """./${project_name}/pytest.ini""")
        ]) {}
    }
}

def build() {
    stage('Build') {
        withCredentials([string(credentialsId: 'docker_registry_url', variable: 'docker_registry_url')]){
            docker.withRegistry(docker_registry_url) {
                image_name = """$image_name:${env.BUILD_ID}"""
                docker_image = docker.build(image_name, """-f $dockerfile_name .""")
            }
        }
    }
}

def test() {
    stage('Test') {
        docker_image.withRun("""-t""") { c -> // c는 container이며 docker 이미지를 run하며 생긴 container를 참조한다. 
            sh """
                docker exec -i ${c.id} pytest tests/ --cov-branch --cov-report=html --cov=main
                docker cp ${c.id}:/mdwalks_clue/htmlcov/. $project_name-htmlcov/ // docker 내부의 workdir가 다른 경우가 있으므로 Dockerfile 확인 필요
            """
            // inside를 사용하지 않은 이유는 inside는 docker 내부에서만 동작하므로 Dockerfile을 수정하지 않고(ex: ssh 설치)
            // 내부의 htmlcov를 외부로 보낼 방법이 없었다.
            // 따라서 withRun을 사용하고 외부의 jenkins에서 docker 명령어로 container에 작업을 수행했다.
        }
    }
}

def copy() {
    stage('Copy') {
        withFolderProperties{
            def remote = [:]
            remote.name = "apache_server"
            remote.pty = true
            remote.host = "192.168.0.40"
            remote.allowAnyHosts = true
            remote.user = "linewalks"
            remote.password = "linewalks7842"
            project_directory = "/var/www/html/share/develop/coverage/"

            echo project_directory
            sshPut remote: remote, from: """$project_name-htmlcov""", into: project_directory, sudo: true
       }
    }
}
```