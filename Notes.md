- after docker login: WARNING! Your password will be stored unencrypted in /home/${USER}/.docker/config.json.
- get container log file location: `./bash/docker.sh logPath <containerName>`
- `docker logs <container> --follow --tail=<# of ending lines to display>`
- [find the host-machine ip mapped inside a docker container](https://stackoverflow.com/questions/24319662/from-inside-of-a-docker-container-how-do-i-connect-to-the-localhost-of-the-mach)
  - On host: `sudo ip addr show docker0` to find host ip.
  - inspect container self ip: `docker exec <container-name> ip addr show eth0`
  - inspect how container see host: 
```
docker exec <container-name> ip route show default | awk '/default/ {print $3}'
```



