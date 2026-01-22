## Installation using Docker

Navigate to ```docker``` folder.
Build the ```frontier_exp:focal``` Docker image:
```bash
./build_docker.sh
```

To create a Docker container for the first time run:
```bash
./first_run_docker.sh
```

If the Docker container is already built and you want to start it, simply do:
```bash
./start_docker.sh
```

You are positioned in ```uav_frontier_exploration_3d/scripts/startup``` folder. The frontier-based exploration planner is launched as tmuxinator sessions as follows:

```sh
./start.sh
```