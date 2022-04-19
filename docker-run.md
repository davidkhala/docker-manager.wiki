## Debug
```
docker run --rm --security-opt label=disabled -v /var/run/docker.sock:/var/run/docker.sock:Z busybox echo it works
```


## common options
[**--rm**](https://docs.docker.com/engine/reference/run/#clean-up---rm)
automatically clean up the container and remove the file system when the container exits
- Default is false

**Default domain binding for host**
```
docker run --add-host=host.docker.internal:host-gateway busybox ping host.docker.internal
```