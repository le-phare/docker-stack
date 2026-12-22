# Changelog

## [2.10.0](https://github.com/le-phare/docker-stack/compare/v2.9.1...v2.10.0) (2026-12-22)


### Features

* add RabbitMQ 4.1 ([71b0c7d](https://github.com/le-phare/docker-stack/commit/71b0c7d52815102527a6a461ed206cdfeba8cec9))
* **rabbitmq:** RabbitMQ 4.4 ([0021996](https://github.com/le-phare/docker-stack/commit/00219960b6b0674c113541981590eb810173dbf1))
* **rabbitmq:** RabbitMQ 4.4 ([349b4e0](https://github.com/le-phare/docker-stack/commit/349b4e0fc1438a4f608767c3ea48ba9806a5aa0e))


### Bug Fixes

* **adminer:** lock to v5.4.2 to prevent BC-break for now ([1b1bf33](https://github.com/le-phare/docker-stack/commit/1b1bf33d88ca30ab7f3841b69f1b4702ef7a0b2f))
* **adminer:** use Adminer 6 ([#69](https://github.com/le-phare/docker-stack/issues/69)) ([39d8bcb](https://github.com/le-phare/docker-stack/commit/39d8bcb3d3ae8e7c821d7f173e729fe54bafd807))
* **adminer:** use aliased database containers names (with hyphens) ([c6a617d](https://github.com/le-phare/docker-stack/commit/c6a617d16eb3fec3000a14e0de5f4fb1fb53fad5))
* **setup:** fix host origins ([#71](https://github.com/le-phare/docker-stack/issues/71)) ([e14649c](https://github.com/le-phare/docker-stack/commit/e14649c34ecc599781faa11764a5bc4e684d8970))
* **setup:** wrong filename ([1decd73](https://github.com/le-phare/docker-stack/commit/1decd73f22bdee9086591fb97281c3ec7351283c))

## [2.9.1](https://github.com/le-phare/docker-stack/compare/v2.9.0...v2.9.1) (2026-07-17)


### Bug Fixes

* **docker:** don't restart manually stopped services ([3640d3d](https://github.com/le-phare/docker-stack/commit/3640d3de2c17eca3ae8d5060a29a8af63438547a))

## [2.9.0](https://github.com/le-phare/docker-stack/compare/v2.8.1...v2.9.0) (2026-02-05)


### Features

* Add Postgres 18 ([#60](https://github.com/le-phare/docker-stack/issues/60)) ([39fa124](https://github.com/le-phare/docker-stack/commit/39fa124c997340b45d73243276bc2f1dec818c8b))

## [2.8.1](https://github.com/le-phare/docker-stack/compare/v2.8.0...v2.8.1) (2025-11-07)


### Bug Fixes

* **caddy:** TLS certificates trust on all platforms ([#34](https://github.com/le-phare/docker-stack/issues/34)) ([004435e](https://github.com/le-phare/docker-stack/commit/004435e1cf24b31b1f99e4400515ec4a1725f220))

## [2.8.0](https://github.com/le-phare/docker-stack/compare/v2.7.1...v2.8.0) (2025-10-17)


### Features

* add RabbitMQ 3.10 ([#51](https://github.com/le-phare/docker-stack/issues/51)) ([e8aab25](https://github.com/le-phare/docker-stack/commit/e8aab25e21bcdd24987712c1d72efeb57ad76a08))
* add RedisInsight ([#53](https://github.com/le-phare/docker-stack/issues/53)) ([8592f72](https://github.com/le-phare/docker-stack/commit/8592f72cea48d482692a86c11db677c42e4dcbcf))

## [2.7.1](https://github.com/le-phare/docker-stack/compare/v2.7.0...v2.7.1) (2025-07-23)


### Bug Fixes

* **adminer:** databases pre-login plugin: set required $_SESSION data ([#47](https://github.com/le-phare/docker-stack/issues/47)) ([e975221](https://github.com/le-phare/docker-stack/commit/e9752213f851e9c69dfd762436b193e1d2bbfa17))
* **rabbitmq:** add missing restart instruction ([c7286ec](https://github.com/le-phare/docker-stack/commit/c7286ec105c728268c38b25adf4769e1d8666419))

## [2.7.0](https://github.com/le-phare/docker-stack/compare/v2.6.0...v2.7.0) (2025-04-04)


### Features

* **adminer:** use Adminer 5 ([#43](https://github.com/le-phare/docker-stack/issues/43)) ([eaaf044](https://github.com/le-phare/docker-stack/commit/eaaf044c2f9d119dc377cf5315c2e918a8aa0a1b))


### Bug Fixes

* **proxy:** use "latest" Docker tag ([#42](https://github.com/le-phare/docker-stack/issues/42)) ([20c7139](https://github.com/le-phare/docker-stack/commit/20c7139214802ca323cd2b5d32dcbba79419e5cd))

## [2.6.0](https://github.com/le-phare/docker-stack/compare/v2.5.0...v2.6.0) (2025-04-04)


### Features

* **adminer:** autologin to PostgreSQL 17 ([#40](https://github.com/le-phare/docker-stack/issues/40)) ([7ae2930](https://github.com/le-phare/docker-stack/commit/7ae2930403c98e38e9687d4275cd6b3e2b714d6a))
* **database:** use official adminer 4 image ([#38](https://github.com/le-phare/docker-stack/issues/38)) ([390ad0a](https://github.com/le-phare/docker-stack/commit/390ad0a5f205d72208930227b7d3e1514196d908))
* **services:** add PostgreSQL 17 ([#35](https://github.com/le-phare/docker-stack/issues/35)) ([30c8f84](https://github.com/le-phare/docker-stack/commit/30c8f84faf5e5e3c9f03fe392473bfc39fc62396))


### Bug Fixes

* **caddy:** Dockerfile, update GitHub actions ([#41](https://github.com/le-phare/docker-stack/issues/41)) ([0997787](https://github.com/le-phare/docker-stack/commit/09977873438c837d5189fb328a5c5e1a6b43e5f8))

## [2.5.0](https://github.com/le-phare/docker-stack/compare/v2.4.0...v2.5.0) (2024-08-30)


### Features

* **adminer:** switch to Adminer Evo, pre-login to database servers ([#32](https://github.com/le-phare/docker-stack/issues/32)) ([0778dc5](https://github.com/le-phare/docker-stack/commit/0778dc523025badff8a7f71ebb0c81e31535fc50))

## [2.4.0](https://github.com/le-phare/docker-stack/compare/v2.3.2...v2.4.0) (2024-07-19)


### Features

* **services:** add facultative watchtower service ([#28](https://github.com/le-phare/docker-stack/issues/28)) ([c3a5d18](https://github.com/le-phare/docker-stack/commit/c3a5d18b391b208f054b4023f12aab80cc37e46d))
* **services:** add postgresql 16 ([#29](https://github.com/le-phare/docker-stack/issues/29)) ([521b5e3](https://github.com/le-phare/docker-stack/commit/521b5e3df2dbb55e67e5f13ee7ee6c9c5bf97a3e))
* **services:** add Rabbitmq 3.8 ([#24](https://github.com/le-phare/docker-stack/issues/24)) ([3429b18](https://github.com/le-phare/docker-stack/commit/3429b18abce69d23a41c0d923eaf84fdb02de9fa))

## [2.3.2](https://github.com/le-phare/docker-stack/compare/v2.3.1...v2.3.2) (2024-01-15)


### Bug Fixes

* **postgres:** patch healthcheck to avoid 'role "root" does not exist' errors ([#22](https://github.com/le-phare/docker-stack/issues/22)) ([6cdc5d0](https://github.com/le-phare/docker-stack/commit/6cdc5d0164de13c4405eae617aba0deca97e31a7))

## [2.3.1](https://github.com/le-phare/docker-stack/compare/v2.3.0...v2.3.1) (2023-10-06)


### Bug Fixes

* **caddy:** remove deprecated `experimental_http3` option, upgrade to 2.7.4 ([#19](https://github.com/le-phare/docker-stack/issues/19)) ([c4f9544](https://github.com/le-phare/docker-stack/commit/c4f9544a450cbcaa49d4caca87ca3ca90ac3671a))

## [2.3.0](https://github.com/le-phare/docker-stack/compare/v2.2.0...v2.3.0) (2023-07-25)


### Features

* PostgreSQL 15 ([8b38666](https://github.com/le-phare/docker-stack/commit/8b386667ea28290a16b4886d92617565dae81c40))


### Bug Fixes

* **adminer:** use PHP instead of cURL for container healthcheck ([61fe1f9](https://github.com/le-phare/docker-stack/commit/61fe1f9a94a4a5d7aac344213513b5e054810ba3))

## [2.2.0](https://github.com/le-phare/docker-stack/compare/v2.1.1...v2.2.0) (2023-04-12)


### Features

* add support for arm64 ([b3b58a8](https://github.com/le-phare/docker-stack/commit/b3b58a8da9127ebce7250ee6521a9f229cb6f756))

## [2.1.1](https://github.com/le-phare/docker-stack/compare/v2.1.0...v2.1.1) (2023-04-05)


### Bug Fixes

* **mysql:** use debian variant of the image ([d402aeb](https://github.com/le-phare/docker-stack/commit/d402aeb0f2d26fa87122dfd7f1240834b2989251))

## 2.1.0 (2023-04-05)


### Features

* add optional gitlab-runner service ([3b33b1d](https://github.com/le-phare/docker-stack/commit/3b33b1df95e7663085fe587090495429365ccb48))
* always restart stack container ([0085608](https://github.com/le-phare/docker-stack/commit/00856087e3c7c90aca33a14ec3816092087c368d))
* cleanup stacks to keep only development stack ([5af897d](https://github.com/le-phare/docker-stack/commit/5af897ddd46f561564f7dbd1a7958f23f9c0f25c))
* **dev:** add pgsql_13.yml ([a8bd2e4](https://github.com/le-phare/docker-stack/commit/a8bd2e4afc8baa183eaf840da166064d9e9b5b17))
* **networks:** update networks to use only two ([2a95bac](https://github.com/le-phare/docker-stack/commit/2a95bacfad45bc0512d2d3a67006379c99a2eced))
* **pgsql:** add postgresql 12 ([f30566e](https://github.com/le-phare/docker-stack/commit/f30566eed79ba844ed1d0808f15d4b895d51b1fb))
* **proxy:** bump caddy version to 2.5.2 ([5daa218](https://github.com/le-phare/docker-stack/commit/5daa2181acd16f0dc3bc83f9a3e96ce777dc171d))
* remove watchtower service ([2abf6cd](https://github.com/le-phare/docker-stack/commit/2abf6cdb5db8fb810fe1ef964a0641b7e53d0864))
* switch to official adminer image ([0c1a52e](https://github.com/le-phare/docker-stack/commit/0c1a52e80f40e0a197edbb26874a10faca3fef4c))


### Bug Fixes

* adminer healtcheck ([87dc9aa](https://github.com/le-phare/docker-stack/commit/87dc9aa7f778d08e1d02b845e502d58a7f2bfeda))
* **pgsql:** add a default password to postgresql ([5efc95f](https://github.com/le-phare/docker-stack/commit/5efc95fe62c646c4dcb5ae201748e70254529fae))
* **proxy:** caddy-docker-proxy new go module name, double dash for caddyfile-path parameter ([#4](https://github.com/le-phare/docker-stack/issues/4)) ([ca76378](https://github.com/le-phare/docker-stack/commit/ca76378e6a5c93a374fa86567a1660090c9e0d70))
* rename mariadb file to be coherent with other database versions ([44d8d78](https://github.com/le-phare/docker-stack/commit/44d8d78e59835c0225a753c18d72e234dd4fb6c5))
* update shebang for setup ([73ec56e](https://github.com/le-phare/docker-stack/commit/73ec56e82bc225c781b5c617831f8de5fc0bd25b))


### Miscellaneous Chores

* prepare 2.1.0 release ([b99fcdf](https://github.com/le-phare/docker-stack/commit/b99fcdf18cc8517950f8a81a5ed82edc8231f32d))

## 2019-04-05

### Nouveautés

- Génération des certificats SSL/TLS pour l'ensemble de la stack `dev`
- Support des requêtes SQL avec `OUTFILE` de mysql vers `/var/lib/mysql`

### Modifications

- Suppression de la configuration Imaprotect ([configuration pour le réseau du phare])
- Suppression du container de documentation
- Suppression des stacks inutilisés
- Renommage de la stack `lephare-systeme` en `production`


## 2017-06-09

 - Passage au format 3.2 (nécessite docker 1.13 ou plus)
 - Séparation des containers de stockage (bd, elastic, ...) pour une stack plus modulable
 - Ajout d'un container de documentation (http://doc.eri.lph)
 - Ajout d'une configuration Imaprotect
 - Ajout d'un readme pour installer et configurer la stack
 - Suppression des adresses *.docker


[configuration pour le réseau du phare]: https://help.lephare.io/t/guide-parametrer-docker-pour-le-reseau-du-phare/486?u=aegypius
