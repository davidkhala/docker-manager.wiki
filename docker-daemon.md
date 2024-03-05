在容器管理的链路中，Docker Engine的实现就是dockerd daemon，它在linux中需要以root运行，dockerd调用containerd，containerd调用containerd-shim，然后才能调用runC。
- containerd-shim: shim起的作用也就是“垫片”，避免父进程退出影响容器的运行

- port 2375 for raw communication
- port 2376 for TLS communication

## Configure on Windows
1. Docker Desktop: Settings -> General -> check [Expose daemon on tcp://localhost:2375 without TLS]
![image](https://github.com/davidkhala/docker-manager/assets/7227589/f65880b0-70ed-45da-9d90-33ebcd983802)
2. Click [Apply & Restart]
3. [Workaround for Docker Desktop bug]: `Quit Docker Desktop` and then run it again.


Ref: https://blog.bartekr.net/2020/09/01/have-problems-with-docker-desktop-for-windows-home-yeah-me-too/
## Configure on linux: systemd vs daemon.json
https://docs.docker.com/engine/install/linux-postinstall/#configure-where-the-docker-daemon-listens-for-connections

> Below options are mutual exclusive

### option: via systemctl
1. `sudo systemctl edit docker.service`
1. Add or modify the following lines, substituting your own values.
```
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -H unix:///var/run/docker.sock -H tcp://0.0.0.0:2375
```
1. restart service
```
sudo systemctl daemon-reload
sudo systemctl restart docker.service
```


### option: `dockerd` configured by daemon.json
1. `sudo vi /etc/docker/daemon.json` and edit like

```
{
  "hosts": ["unix:///var/run/docker.sock", "tcp://0.0.0.0:2375"]
}
```
2. `sudo dockerd &`
3. check result by `sudo netstat -lntp | grep dockerd`

## Test
**Ping the docker socket**
```
sudo curl -H "Content-Type: application/json" --unix-socket /var/run/docker.sock http://localhost/_ping
```
Or **Ping the API endpoint**
```
curl http://localhost:2375/_ping
```
Or use another docker host by specifying global flag `-H`
```
docker -H tcp://127.0.0.1:2375 ps
```