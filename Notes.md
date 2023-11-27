## About Docker
- after docker login: WARNING! Your password will be stored unencrypted in /home/${USER}/.docker/config.json.
- get container log file location: `./bash/docker.sh logPath <containerName>`
- `docker logs <container> --follow --tail=<# of ending lines to display>`
- [find the host-machine ip mapped inside a docker container](https://stackoverflow.com/questions/24319662/from-inside-of-a-docker-container-how-do-i-connect-to-the-localhost-of-the-mach)
  - `docker run <image-name> --add-host=host.docker.internal:host-gateway`





