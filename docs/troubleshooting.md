# Nginx Proxy Manager 문제 해결

대상 VM에서 프로젝트 상태를 먼저 확인합니다. 로그에 인증 값이 있을 수 있으므로 외부에 공유하기 전에 가리세요.

```bash
cd /app/npm-docker
sudo docker compose config --quiet
sudo docker compose ps -a
sudo docker compose logs --tail 50
```

## 관리 화면 연결 실패

HTTP 프록시 포트와 관리 포트를 구분합니다. 실습에서는 8181이 관리 포트입니다.

## 인증서가 보이지 않음

기존 `npm_data/cert`와 `/etc/letsencrypt` 연결을 확인합니다. 빈 폴더로 덮지 마세요.

## 실행할 때마다 컨테이너가 바뀜

템플릿 작업이 변경으로 보고한 파일과 입력값을 비교합니다. 실행 중인 컨테이너를 먼저 내리지 말고 설정 변경과 중지 상태 복구를 구분하세요.

## codesuiteapp.user를 찾을 수 없음

플레이북 옆 `roles/codesuiteapp.user/tasks/main.yml`이 있는지 확인합니다. 디렉터리 이름을 저장소 이름과 혼동하지 마세요.

[README로 돌아가기](../README.md)
