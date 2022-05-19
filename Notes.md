## About Docker
- after docker login: WARNING! Your password will be stored unencrypted in /home/${USER}/.docker/config.json.
- get container log file location: `./bash/docker.sh logPath <containerName>`
- `docker logs <container> --follow --tail=<# of ending lines to display>`
- [find the host-machine ip mapped inside a docker container](https://stackoverflow.com/questions/24319662/from-inside-of-a-docker-container-how-do-i-connect-to-the-localhost-of-the-mach)
  - `docker run <image-name> --add-host=host.docker.internal:host-gateway`

- 在容器管理的链路中，Docker Engine的实现就是dockerd daemon，它在linux中需要以root运行，dockerd调用containerd，containerd调用containerd-shim，然后才能调用runC。顾名思义shim起的作用也就是“垫片”，避免父进程退出影响容器的运行




