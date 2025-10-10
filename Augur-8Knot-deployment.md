## Requirements

* [Docker](https://www.docker.com/), including `docker compose` (on Linux distributions it may be a separate package than base Docker)
* [Git](https://git-scm.com/)

## Deployment

### Augur

We use the [Docker compose deployment strategy](https://oss-augur.readthedocs.io/en/main/docker/quick-start.html).
Clone the Git repository:

```sh
git clone https://github.com/UCL-ARC/augur
```

Create the `.env` file as [explained in the documentation](https://oss-augur.readthedocs.io/en/main/docker/getting-started.html#docker-compose), populate the files `repos.csv` and `repo_groups.csv` as appropriate (see the docs about the commands [`augur db add-repo-groups`](https://oss-augur.readthedocs.io/en/main/getting-started/command-line-interface/db.html#add-repo-groups) and [`augur db add-repos`](https://oss-augur.readthedocs.io/en/main/getting-started/command-line-interface/db.html#add-repos) for more information) and then you can start the deployment with

```
docker compose up --build
```

The Augur dashboard should be accessible on port 5002 (e.g. http://localhost:5002), while the Flower dashboard for debugging the data collection is on port 5555 (e.g. http://localhost:5555).

### 8Knot

Also in this case we'll use the Docker compose deployment strategy, connecting to the Augur deployment used for the backedn.
Clone the Git repository:

```sh
git clone https://github.com/UCL-ARC/8Knot
```

Create the `.env` file as [explained in the README](https://github.com/oss-aspen/8Knot/blob/abf4cc335f267ace6d5c37a0e149d9e742d9cb25/README.md#credentials) and then you can start the runtime with

```sh
docker compose up --build --scale worker-query=2 --scale worker-callback=2
```

The 8Knot dashboard should be accessible on port 8080 (e.g. http://localhost:8080).