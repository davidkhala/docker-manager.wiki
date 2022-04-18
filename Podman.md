### No dockerd
Podman doesn't run a daemon like docker does, so [there's no docker.sock to mount](https://github.com/containers/podman/issues/6015#issuecomment-620567391) (unless you're also running docker in parallel on the same host).
