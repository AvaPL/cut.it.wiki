## Scripts
There are two main scripts, `run.sh` for starting and `stop.sh` for stopping the project.

### `run.sh`
Uses Docker Compose with `docker-compose.yml` and `.env` files in `docker` directory to start the project. A `-i` or `--images` arguments can be supplied to also use [SBT Native Packager](https://github.com/sbt/sbt-native-packager) to build Docker images before running Docker Compose, for example:
```bash
./run.sh --images
```

### `stop.sh`
Currently just runs `docker-compose down` to stop the project.