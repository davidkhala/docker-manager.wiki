在容器管理的链路中，Docker Engine的实现就是dockerd daemon，它在linux中需要以root运行，dockerd调用containerd，containerd调用containerd-shim，然后才能调用runC。
- containerd-shim: shim起的作用也就是“垫片”，避免父进程退出影响容器的运行
- convention: port 2375 for raw communication
- convention: port 2376 for TLS communication
- No multiple dockerd in same machine simutaneously
  - `failed to start daemon, ensure docker is not running or delete /var/run/docker.pid: process with PID 131867 is still running`
- ![image](https://github.com/davidkhala/docker-manager/assets/7227589/309bebe8-fce0-4cdf-8f6b-88b9f78e1145)


## Configure on Windows
1. Docker Desktop: Settings -> General -> check [Expose daemon on tcp://localhost:2375 without TLS]
![image](https://github.com/davidkhala/docker-manager/assets/7227589/f65880b0-70ed-45da-9d90-33ebcd983802)
2. Click [Apply & Restart]
3. [Workaround for Docker Desktop bug]: `Quit Docker Desktop` and then run it again.


Ref: https://blog.bartekr.net/2020/09/01/have-problems-with-docker-desktop-for-windows-home-yeah-me-too/
## Configure on linux
https://docs.docker.com/engine/install/linux-postinstall/#configure-where-the-docker-daemon-listens-for-connections

> inline config and daemon.json config are mutual exclusive

### config option: inline config 
`/usr/bin/dockerd -H unix:///var/run/docker.sock -H tcp://127.0.0.1:2375`


### config option: configured by daemon.json
1. `sudo vi /etc/docker/daemon.json` or `~/.config/docker/daemon.json` (for rootless) and edit like

    ```
    {
      ...
      "hosts": ["unix:///var/run/docker.sock", "tcp://0.0.0.0:2375"]
    }
    ```

### run option: `systemd` (rootful)
1. configure service
    `sudo systemctl edit docker.service` to add or modify the following lines, substituting your own values.

    ```inline config example
    [Service]
    ExecStart=
    ExecStart=/usr/bin/dockerd -H unix:///var/run/docker.sock -H tcp://0.0.0.0:2375 
    ```
    
    or create a `docker.conf`
    ```daemon.json config example
    sudo curl https://raw.githubusercontent.com/davidkhala/linux-utils/main/apps/docker/docker.conf --create-dirs -o /etc/systemd/system/docker.service.d/docker.conf
    ```
1. restart service
    ```
    sudo systemctl daemon-reload
    sudo systemctl restart docker.service
    ```
### run option: direct run
1. `sudo /usr/bin/dockerd`
1. check result by `sudo netstat -lntp | grep dockerd`


## Test
**Ping the docker socket**
```
sudo curl --unix-socket /var/run/docker.sock http://localhost/_ping
```
Or **Ping the API endpoint**
```
curl http://localhost:2375/_ping
```
Or use another docker host by specifying global flag `-H`
```
docker -H tcp://127.0.0.1:2375 ps
```