## Debug
```
docker run --rm --security-opt label=disabled -v /run/podman/podman.sock:/var/run/docker.sock busybox echo it works
```

**Ping the docker socket**
```
sudo curl -H "Content-Type: application/json" --unix-socket /var/run/docker.sock http://localhost/_ping
```
## common options
[**--rm**](https://docs.docker.com/engine/reference/run/#clean-up---rm)
automatically clean up the container and remove the file system when the container exits
- Default is false
