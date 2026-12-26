# Ansible Role: Nginx Proxy Manager

## Deployment notes

To coexist with Nginx, override npm_http_port to 18080 and npm_https_port to 18443. Check npm_admin_port separately.

Requires community.docker >= 3.6 and the Docker Compose v2 CLI plugin. The module uses Docker CLI discovery instead of docker_compose_bin. Provision the external network first if use_dkr_net is enabled. The role reconciles the project without running compose down.
