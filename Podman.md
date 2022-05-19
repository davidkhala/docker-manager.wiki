### No dockerd
Podman doesn't run a daemon like docker does, so [there's no docker.sock to mount](https://github.com/containers/podman/issues/6015#issuecomment-620567391) (unless you're also running docker in parallel on the same host).
podman直接调用OCI runtime（runC），通过common作为容器进程的管理工具，但不需要dockerd这种以root身份运行的守护进程。
