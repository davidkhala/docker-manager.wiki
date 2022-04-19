## Configure: systemd vs daemon.json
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