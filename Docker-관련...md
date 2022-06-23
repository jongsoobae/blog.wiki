## AWS ECS
- 일단 편하게 생각하면, docker compose 대신 definition.json 을 설정하고 AWS LB 를 통해서 서비스 함.

ELB -> ecs service -> ecr 의 느낌.

## Docker context
- default           Current DOCKER_HOST based configuration   unix:///var/run/docker.sock                            <- docker 설치
- desktop-linux *                                             unix:///home/jongsoobae/.docker/desktop/docker.sock    <- docker desktop 에서 설치                     
- rootless          Rootless mode                             unix:///run/user/1000/docker.sock                      <- docker rootless 로 설치

  컨텍스트로 보기 좋게 정리 해주긴 하는데 포트 설정등은 공유함.
포트나 네트워크 분리할 수 있는지 좀 더 확인 필요.

## Docker dev environments
github repo 기준으로 생성 해줌.  
프로젝트의 .docker/docker-compose.yaml 파일에 의거 (없으면 해당 프로젝트의 언어를 기반으로 자체적으로 개발중인 dev env 기반의 docker container 가 생성 됨)  
해서 docker container 가 생성됨.  
실질적으로 직접 docker-compose 로 띄운 후에 docker exec -it {container} bash 로 접속한 거랑 다를게 없음.  