## Scripts
There are two main scripts, `run.sh` for starting and `stop.sh` for stopping the project.

### `run.sh`
Uses Docker Compose to start the project. There are two profiles: `infra` and `cut.it`:
* `infra` - starts only the services that are not a part of the repository ie. Zookeeper, Kafka and Elasticsearch. It is used mainly for development purposes, for example testing a single service locally.
* `cut.it` - starts `cut-link` and `link-store` containers in addition to containers from `infra`.
`-i` or `--images` argument can be supplied to also use [SBT Native Packager](https://github.com/sbt/sbt-native-packager) to build Docker images before running Docker Compose. 

Example usage:
```bash
./run.sh --images cut.it
```

### `stop.sh`
Runs `docker-compose down` to stop the project using specified profile used previously in `run.sh`.

Example usage:
```bash
./stop.sh cut.it
```