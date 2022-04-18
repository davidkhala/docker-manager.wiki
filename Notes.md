- after docker login: WARNING! Your password will be stored unencrypted in /home/${USER}/.docker/config.json.
- get container log file location: `./bash/docker.sh logPath <containerName>`
- `docker logs <container> --follow --tail=<# of ending lines to display>`


## Debug
```
docker run --rm --security-opt label=disabled busybox echo it works
```
## --rm
automatically clean up the container and remove the file system when the container exits
https://docs.docker.com/engine/reference/run/#clean-up---rm
- Default is false