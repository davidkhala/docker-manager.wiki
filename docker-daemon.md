## Configure: systemd vs daemon.json
https://docs.docker.com/engine/install/linux-postinstall/#configure-where-the-docker-daemon-listens-for-connectios
### systemctl
1. `sudo systemctl edit docker.service`
1. Add or modify the following lines, substituting your own values.
```
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -H fd:// -H tcp://127.0.0.1:2375
```
1. save and restart
```
sudo systemctl daemon-reload
sudo systemctl restart docker.service
```
## Test
**Ping the docker socket**
```
sudo curl -H "Content-Type: application/json" --unix-socket /var/run/docker.sock http://localhost/_ping
```