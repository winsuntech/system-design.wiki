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

# Daemon

https://docs.docker.com/engine/reference/commandline/daemon/

For running multiple docker daemon instances on single host, the following system resources must be exclusive for each docker daemon instance:

1. `bridge`, network bridge to attach container, default: `docker0`
2. `exec-root`, root of the docker execdriver, default: `/var/run/docker`
3. `graph`, root of the docker runtime, default: `/var/lib/docker`
4. `host`, daemon socket(s) to connect to, default: `/var/run/docker.sock`, unix domain socket
5. `pidfile`, default: `/var/run/docker.pid`

Besides, the following option may have configuration files. They'd better to be kept in the same place with corresponding docker daemon exec-root and graph folder.

```
--config-file=/etc/docker/daemon.json
--tlscacert=~/.docker/ca.pem         Trust certs signed only by this CA
--tlscert=~/.docker/cert.pem         Path to TLS certificate file
--tlskey="~/.docker/key.pem 
```

See the unit file, there is EnvironmentFile for one more layer abstraction.
```
/etc/default/docker
```

Also, there is a key.json (instead of pem) file located in
```
/etc/docker/
```

Don't know if it is used by docker daemon.

# Our Configuration:

There should be 3 docker daemons running on host.

* wisnuchost, which is used to run the wisnuc system supervisor container
* wisnucapps, which is used to run the wisnuc app container
* docker0, the default one, used to run third party docker app

host: (only one)

* bridge: host0
* exec-root: /var/run/wisnuchost (folder)
* graph: /var/lib/wisnuchost (folder)
* host: /var/run/wisnuchost.sock (unix socket, group: docker)
* pidfile: /var/run/wisnuchost.pid

apps:

* bridge: app0
* exec-root: /mnt/0/docker/wisnuc/exec-root
* graph: /mnt/0/docker/wisnuc/graph
* host: /mnt/0/docker/wisnuc/docker.sock (unix socket, group: docker)
* pidfile: /mnt/0/docker/wisnuc/docker.pid

third-party

* bridge: docker0
* exec-root: /mnt/0/docker/dockerhub/exec-root
* graph: /mnt/0/docker/dockerhub/graph
* host: /mnt/0/docker/dockerhub/docker.sock (unix socket, group: docker)
* pidfile: /mnt/0/docker/dockerhub/docker.pid





