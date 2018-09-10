docker 에서 컨테이너를 관리 하기 위해



1. 실행되고 있는 컨테이너 확인

`docker ps`



2. 정지 되어 있는 컨테이너 확인

`docker ps -a`



3. 마음에 드는(?) 컨테이너 저장 상태 까지를 이미지로 업데이트(커밋 하기)

`docker commit 컨테이너아이디 이미지별칭`



4. 컨테이너 삭제

`docker rm [컨테이너아이디, ...]`



5. 삭제 컨테이너 확인

`2번과 동일하게  docker ps -a`



6. 컨테이너 전체 삭제

`docker rm 'docker ps -a -q'`



※ 홑따옴표가 아니라 esc 키 밑에 있는 어퍼스트로피 임에 주의 하자. 



7. 컨테이너 멈추기

`docker stop 컨테이너아이디`



8. 컨테이너 시작하기

`docker start 컨테이너아이디`



9. 시작한 컨테이너 환경 진입하기

`docker attach 컨테이너아이디`



출처: http://tax1.tistory.com/category/Dev [세무사 서찬영 세무회계 사무소]




모든 컨테이너 삭제하기

`docker stop $(docker ps -a -q)`

`docker rm $(docker ps -a -q)`



모든 이미지 삭제하기

`docker rmi $(docker images -q)`



Exit 상태의 모든 컨테이너 삭제하기

`docker rm $(docker ps --filter 'status=exited' -a -q)`

출처 : http://behonestar.tistory.com/85