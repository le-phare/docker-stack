# UPGRADE RabbitMQ 4.1 to 4.4

`./rabbitmq/4.yml` now runs RabbitMQ 4.4. RabbitMQ does not upgrade a 4.1 node to 4.4 directly: the node goes
through 4.2, with all its feature flags enabled before each upgrade, `khepri_db` included (Khepri replaces Mnesia
as the metadata store from 4.3 on). See the [upgrade guide](https://www.rabbitmq.com/docs/upgrade). Starting 4.4
on a volume left by 4.1 is not supported.

Run the commands below from the stack directory.

## Without the data

If you don't need the data of `rabbitmq_4`, remove its volume and start 4.4 from scratch:

```shell
docker compose rm --stop --force rabbitmq_4
docker volume ls --quiet --filter name=rabbitmq_4 # the volume to remove with docker volume rm
docker compose up -d rabbitmq_4
```

## Keeping the data

1. While `rabbitmq_4` still runs 4.1, enable all its feature flags:

   ```shell
   docker compose exec rabbitmq_4 rabbitmqctl enable_feature_flag all
   ```

2. Optionally, back up the volume:

   ```shell
   docker compose stop rabbitmq_4
   docker run --rm --entrypoint tar -v <volume>:/data:ro -v "$PWD":/backup rabbitmq:4.1-management \
       czf /backup/rabbitmq_4-4.1.tgz -C /data .
   ```

3. Move to 4.2: set `image: rabbitmq:4.2-management` in `./rabbitmq/4.yml`, then:

   ```shell
   docker compose up -d rabbitmq_4
   until docker compose exec rabbitmq_4 rabbitmq-diagnostics -q check_running; do sleep 2; done
   docker compose exec rabbitmq_4 rabbitmqctl enable_feature_flag all
   ```

4. Move to 4.4: put back `image: rabbitmq:4.4-management` in `./rabbitmq/4.yml`, then:

   ```shell
   docker compose up -d rabbitmq_4
   until docker compose exec rabbitmq_4 rabbitmq-diagnostics -q check_running; do sleep 2; done
   docker compose exec rabbitmq_4 rabbitmqctl enable_feature_flag all
   ```

RabbitMQ does not support downgrades: to go back to 4.1, restore the backup into the emptied volume and run
`rabbitmq:4.1-management`.

# UPGRADE 2.0

## Cleanup

Remove your `.env` file and copy `.env.dist` as `.env`
Backup your `docker-compose.override.yml`

## Start the new stack

[Follow instructions in the README.md](./README.md)

## Cleanup orphaned containers

```
docker compose up -d --remove-orphans
```

## Fix your projects

There is only two networks in this stack :

  - __public__: representing what is expose to your computer
  - __private__: representing what is expose to your application

To make it simple:

  - proxy ➡ public
  - everything else ➡ private

The new routing system use [Caddy](https://caddyserver.com/v2) leveraging HTTP 1, 2 & 3.

It use docker labels instead of environment vars:

```diff
 services:
   web:
     image: docker.io/lephare/apache:2.4
     environments:
       VIRTUAL_HOST: mydomain.${DOCKER_HOST_SUFFIX:-local}
-      HTTPS_REDIRECT: nohttp
-      VIRTUAL_PORT: 8080
+   labels:
+      caddy: mydomain.nla.lph # this was the former VIRTUAL_HOST var
+      caddy.tls: internal # tells Caddy to generate a SSL/TLS certificate for you
+      caddy.reverse_proxy: '{{ upstreams 8080 }}' # configure internal routing
```
