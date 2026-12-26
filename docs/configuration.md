# Nginx Proxy Manager 설정

[시작 가이드](getting-started.md)의 `site.yml`에서 `vars` 아래 값을 조정합니다. 서로 다른 서비스를 같은 호스트에 배포할 때는 이미지와 경로, 네트워크 변수를 role별로 분리하세요.

| 변수 | 기본값 또는 입력 조건 | 동작 |
| --- | --- | --- |
| `npm_http_port` | 8080 | 호스트에 게시하는 포트입니다. 예제에서는 18080으로 변경합니다. |
| `npm_home` | /app/npm-docker | Compose 프로젝트 경로입니다. |
| `npm_image` / `npm_ver` | jc21/nginx-proxy-manager / latest | 배포 전에 검증한 이미지 태그를 고정하세요. |
| `use_dkr_net` / `dkr_network` | false / devops_net | 활성화 시 기존 외부 네트워크에 연결합니다. |
| `npm_https_port` | 8443 | 컨테이너 443으로 전달합니다. 예제는 18443입니다. |
| `npm_admin_port` | 8181 | 컨테이너의 관리 포트 81로 전달합니다. |
| `npm_data` | /data/data | 컨테이너 /data에 연결하고 하위 cert를 /etc/letsencrypt에 연결합니다. |

외부 네트워크를 사용하려면 먼저 [Docker role](https://github.com/codesuiteapp/ansible-role-docker)에서 네트워크를 생성하세요. 대상 VM에서 `sudo docker network inspect devops_net`으로 확인합니다.

[기본 변수](../defaults/main.yml) · [경로 변수](../vars/main.yml) · [Compose 템플릿](../templates/docker-compose.yml.j2)

[README로 돌아가기](../README.md)
