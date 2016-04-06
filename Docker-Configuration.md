Ubuntu Default

In 16.04 beta2 version, official docker installation won't work on ubuntu core, so we choose the ubuntu flavored docker package, the docker.io.

There are two systemd unit files configuring docker service, one for (Docker Remote API) socket and the other for service.
```
# /lib/systemd/system/docker.socket

[Unit]
Description=Docker Socket for the API
PartOf=docker.service

[Socket]
ListenStream=/var/run/docker.sock
SocketMode=0660
SocketUser=root
SocketGroup=docker

[Install]
WantedBy=sockets.target
```

```
# /lib/systemd/system/docker.service

[Unit]
Description=Docker Application Container Engine
Documentation=https://docs.docker.com
After=network.target docker.socket
Requires=docker.socket

[Service]
Type=notify
# the default is not to use systemd for cgroups because the delegate issues still
# exists and systemd currently does not support the cgroup feature set required
# for containers run by docker
EnvironmentFile=-/etc/default/docker
ExecStart=/usr/bin/docker daemon -H fd:// $DOCKER_OPTS
MountFlags=slave
LimitNOFILE=1048576
LimitNPROC=1048576
LimitCORE=infinity
# Uncomment TasksMax if your systemd version supports it.
# Only systemd 226 and above support this version.
TasksMax=infinity
TimeoutStartSec=0
# set delegate yes so that systemd does not reset the cgroups of docker containers
Delegate=yes

[Install]
WantedBy=multi-user.target
```

The default docker (network) bridge is `docker0`. Docker daemon will automatically create this bridge during startup. But if you want to use a different bridge, you must create it manually.

In systemd, creating a bridge is easy. All you need is just a netdev unit file, located in `/etc/systemd/network/` folder, such as:
```
# filename: /etc/systemd/network/conductor0.netdev
[NetDev]
Name=conductor0
Kind=bridge
```

There is no requirement for file name pattern to be the same with bridge name. Files placed /lib systemd folder also works, but the ones in /etc folder have the highest priority. For more information see:

Reference:
https://www.freedesktop.org/software/systemd/man/systemd.netdev.html

