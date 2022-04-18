## Configure: systemd vs daemon.json
https://docs.docker.com/engine/install/linux-postinstall/#configure-where-the-docker-daemon-listens-for-connectios

for both option, restart daemon afterwards
```
sudo systemctl daemon-reload
sudo systemctl restart docker.service
```

### option: via systemctl
1. `sudo systemctl edit docker.service`
1. Add or modify the following lines, substituting your own values.
```
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -H fd:// -H tcp://127.0.0.1:2375
```


### option: via daemon.json
`vi /etc/docker/daemon.json` and edit like

```
{
  "hosts": ["unix:///var/run/docker.sock", "tcp://127.0.0.1:2375"]
}
```
## Test
**Ping the docker socket**
```
sudo curl -H "Content-Type: application/json" --unix-socket /var/run/docker.sock http://localhost/_ping
```