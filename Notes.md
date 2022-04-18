- after docker login: WARNING! Your password will be stored unencrypted in /home/${USER}/.docker/config.json.
- get container log file location: `./bash/docker.sh logPath <containerName>`
- `docker logs <container> --follow --tail=<# of ending lines to display>`

**Ping the docker socket**
```
sudo curl -H "Content-Type: application/json" --unix-socket /var/run/docker.sock http://localhost/_ping
```