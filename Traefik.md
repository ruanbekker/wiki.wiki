## Traefik

Traefik is a modern HTTP reverse proxy and load balancer made to deploy microservices with ease.

### Proxy Example:

```yml
version: "3.4"

services:
  traefik:
    image: traefik:1.5.1
    command: --web --healthcheck --docker --docker.swarmmode --docker.watch  --logLevel=DEBUG --accesslog --accesslog.format="json"
    ports:
      - "80:80"
      - "8080:8080"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /dev/null:/traefik.toml

    labels:
      - "traefik.enable=false"
    networks:
      - traefik
    deploy:
      mode: global
      placement:
        constraints: [node.role == manager]
      restart_policy:
        condition: any
      update_config:
        order: start-first
        failure_action: rollback

networks:
  traefik:
    driver: overlay
```

### App Example:

```yml
version: '3.4'

services:
  web:
    image: "repo-name/application-name:2.0.0"
    networks:
      - traefik_traefik
    env_file:
      - "env"
    environment:
      - "APP_OWNER=RUAN"
      - "APP_NAME=application_name"
      - "DEBUG_ENABLED=yes"
    healthcheck:
      test: curl -f http://localhost:3000/status || exit 1
      interval: 30s
      timeout: 3s
      retries: 3
    deploy:
      placement:
        constraints: [node.role == worker]
      labels:
        traefik.port: 3000
        traefik.backend.loadbalancer.swarm: "true"
        traefik.frontend.rule: "Host:app1.ruanbekker.com, app1.cloud.ruanbekker.com"
        traefik.docker.network: "traefik_traefik"
        com.df.scaleMax: "100"
        com.df.scaleMin: "10" 
      mode: replicated
      replicas: 5
      restart_policy:
        condition: any
      update_config:
        parallelism: 1
        delay: 70s
        order: start-first
        failure_action: rollback
    command:
      bash -c "start_me.sh"
    logging:
      driver: "syslog"
      options:
        syslog-address: "tcp://10.0.5.12:123"

networks:
  traefik_traefik:
    external: true
```

## Dependencies:

- [Syslog Server](https://www.digitalocean.com/community/tutorials/how-to-centralize-logs-with-rsyslog-logstash-and-elasticsearch-on-ubuntu-14-04)