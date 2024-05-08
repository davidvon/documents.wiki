root@ubuntu-virtual-machine:~# docker inspect bridge
[
    {
        "Name": "bridge",
        "Id": "9b64dac18d77e0b57bb3341e9c698ae3d3e4ccc4c37bfb2f60d2bfbd66c8a663",
        "Created": "2024-05-08T21:48:23.571387534+08:00",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": null,
            "Config": [
                {
                    "Subnet": "172.17.0.0/16",
                    "Gateway": "172.17.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Ingress": false,
        "ConfigFrom": {
            "Network": ""
        },
        "ConfigOnly": false,
        "Containers": {
            "a11022491cf5f5e00b412d7b46e9064734070a12e517b8594579ffc6e7930590": {
                "Name": "gbase8a",
                "EndpointID": "388cdde6165fff96fd7d559b44157fcc7b2328e09e7279db9214bd10fbc94d29",
                "MacAddress": "02:42:ac:11:00:02",
                "IPv4Address": "172.17.0.2/16",
                "IPv6Address": ""
            }
        },
        "Options": {
            "com.docker.network.bridge.default_bridge": "true",
            "com.docker.network.bridge.enable_icc": "true",
            "com.docker.network.bridge.enable_ip_masquerade": "true",
            "com.docker.network.bridge.host_binding_ipv4": "0.0.0.0",
            "com.docker.network.bridge.name": "docker0",
            "com.docker.network.driver.mtu": "1500"
        },
        "Labels": {}
    }
]
root@ubuntu-virtual-machine:~# docker inspect gbase8a
[
    {
        "Id": "a11022491cf5f5e00b412d7b46e9064734070a12e517b8594579ffc6e7930590",
        "Created": "2024-05-08T13:51:01.036646019Z",
        "Path": "sh",
        "Args": [
            "start.sh"
        ],
        "State": {
            "Status": "running",
            "Running": true,
            "Paused": false,
            "Restarting": false,
            "OOMKilled": false,
            "Dead": false,
            "Pid": 39030,
            "ExitCode": 0,
            "Error": "",
            "StartedAt": "2024-05-08T13:51:01.544726301Z",
            "FinishedAt": "0001-01-01T00:00:00Z"
        },
        "Image": "sha256:cc1471f767e576a9c3d23b903f0ece4d7980e442e553baef7103656f37145b72",
        "ResolvConfPath": "/var/lib/docker/containers/a11022491cf5f5e00b412d7b46e9064734070a12e517b8594579ffc6e7930590/resolv.conf",
        "HostnamePath": "/var/lib/docker/containers/a11022491cf5f5e00b412d7b46e9064734070a12e517b8594579ffc6e7930590/hostname",
        "HostsPath": "/var/lib/docker/containers/a11022491cf5f5e00b412d7b46e9064734070a12e517b8594579ffc6e7930590/hosts",
        "LogPath": "/var/lib/docker/containers/a11022491cf5f5e00b412d7b46e9064734070a12e517b8594579ffc6e7930590/a11022491cf5f5e00b412d7b46e9064734070a12e517b8594579ffc6e7930590-json.log",
        "Name": "/gbase8a",
        "RestartCount": 0,
        "Driver": "overlay2",
        "Platform": "linux",
        "MountLabel": "",
        "ProcessLabel": "",
        "AppArmorProfile": "unconfined",
        "ExecIDs": null,
        "HostConfig": {
            "Binds": null,
            "ContainerIDFile": "",
            "LogConfig": {
                "Type": "json-file",
                "Config": {}
            },
            "NetworkMode": "default",
            "PortBindings": {
                "5258/tcp": [
                    {
                        "HostIp": "",
                        "HostPort": "5258"
                    }
                ]
            },
            "RestartPolicy": {
                "Name": "no",
                "MaximumRetryCount": 0
            },
            "AutoRemove": false,
            "VolumeDriver": "",
            "VolumesFrom": null,
            "ConsoleSize": [
                57,
                237
            ],
            "CapAdd": null,
            "CapDrop": null,
            "CgroupnsMode": "private",
            "Dns": [],
            "DnsOptions": [],
            "DnsSearch": [],
            "ExtraHosts": null,
            "GroupAdd": null,
            "IpcMode": "private",
            "Cgroup": "",
            "Links": null,
            "OomScoreAdj": 0,
            "PidMode": "",
            "Privileged": true,
            "PublishAllPorts": false,
            "ReadonlyRootfs": false,
            "SecurityOpt": [
                "label=disable"
            ],
            "UTSMode": "",
            "UsernsMode": "",
            "ShmSize": 67108864,
            "Runtime": "runc",
            "Isolation": "",
            "CpuShares": 0,
            "Memory": 0,
            "NanoCpus": 0,
            "CgroupParent": "",
            "BlkioWeight": 0,
            "BlkioWeightDevice": [],
            "BlkioDeviceReadBps": [],
            "BlkioDeviceWriteBps": [],
            "BlkioDeviceReadIOps": [],
            "BlkioDeviceWriteIOps": [],
            "CpuPeriod": 0,
            "CpuQuota": 0,
            "CpuRealtimePeriod": 0,
            "CpuRealtimeRuntime": 0,
            "CpusetCpus": "",
            "CpusetMems": "",
            "Devices": [],
            "DeviceCgroupRules": null,
            "DeviceRequests": null,
            "MemoryReservation": 0,
            "MemorySwap": 0,
            "MemorySwappiness": null,
            "OomKillDisable": null,
            "PidsLimit": null,
            "Ulimits": null,
            "CpuCount": 0,
            "CpuPercent": 0,
            "IOMaximumIOps": 0,
            "IOMaximumBandwidth": 0,
            "MaskedPaths": null,
            "ReadonlyPaths": null
        },
        "GraphDriver": {
            "Data": {
                "LowerDir": "/var/lib/docker/overlay2/ef963ae2d67b9770fcd7b88688164a8fca8dd7e6452b86fce146d3bed9bf76c9-init/diff:/var/lib/docker/overlay2/ab9890f98868faa98b056e17a263cd923bd3120d1da2c86ca0f82e7be3960050/diff:/var/lib/docker/overlay2/638f43fc43fae309fb0ebaade5d9ad1e712755cebf819289439dcd40697f8bbf/diff:/var/lib/docker/overlay2/a8749e54efc596ff60de4654cab7b5b66d8751d7b67bde3e53cf092dbde69403/diff:/var/lib/docker/overlay2/18e25ad4dbff02259b6e8e6f307d8a9082ee2b7076f36c59f05cb318749bb96c/diff:/var/lib/docker/overlay2/5dffe97b57dfbb727ae8ced61492c84bcf9dd7369351e3b5421cdf4166fa5b67/diff:/var/lib/docker/overlay2/c19a0757b8f907e1b021250a4207cb346ac3222cd7f53b88f712c52c3d0bb1f6/diff",
                "MergedDir": "/var/lib/docker/overlay2/ef963ae2d67b9770fcd7b88688164a8fca8dd7e6452b86fce146d3bed9bf76c9/merged",
                "UpperDir": "/var/lib/docker/overlay2/ef963ae2d67b9770fcd7b88688164a8fca8dd7e6452b86fce146d3bed9bf76c9/diff",
                "WorkDir": "/var/lib/docker/overlay2/ef963ae2d67b9770fcd7b88688164a8fca8dd7e6452b86fce146d3bed9bf76c9/work"
            },
            "Name": "overlay2"
        },
        "Mounts": [],
        "Config": {
            "Hostname": "gbase8a",
            "Domainname": "",
            "User": "gbase",
            "AttachStdin": true,
            "AttachStdout": true,
            "AttachStderr": true,
            "ExposedPorts": {
                "5258/tcp": {}
            },
            "Tty": true,
            "OpenStdin": true,
            "StdinOnce": true,
            "Env": [
                "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
            ],
            "Cmd": [
                "sh",
                "start.sh"
            ],
            "Image": "shihd/gbase8a:1.0",
            "Volumes": null,
            "WorkingDir": "/home/gbase",
            "Entrypoint": null,
            "OnBuild": null,
            "Labels": {
                "maintainer": "shihd@fastmail.com",
                "org.label-schema.build-date": "20191001",
                "org.label-schema.license": "GPLv2",
                "org.label-schema.name": "CentOS Base Image",
                "org.label-schema.schema-version": "1.0",
                "org.label-schema.vendor": "CentOS"
            }
        },
        "NetworkSettings": {
            "Bridge": "",
            "SandboxID": "6976d3dfaff6724fee9dea300a32947825946b34227b5fc014a9c0e9f9283ed6",
            "HairpinMode": false,
            "LinkLocalIPv6Address": "",
            "LinkLocalIPv6PrefixLen": 0,
            "Ports": {
                "5258/tcp": [
                    {
                        "HostIp": "0.0.0.0",
                        "HostPort": "5258"
                    },
                    {
                        "HostIp": "::",
                        "HostPort": "5258"
                    }
                ]
            },
            "SandboxKey": "/var/run/docker/netns/6976d3dfaff6",
            "SecondaryIPAddresses": null,
            "SecondaryIPv6Addresses": null,
            "EndpointID": "388cdde6165fff96fd7d559b44157fcc7b2328e09e7279db9214bd10fbc94d29",
            "Gateway": "172.17.0.1",
            "GlobalIPv6Address": "",
            "GlobalIPv6PrefixLen": 0,
            "IPAddress": "172.17.0.2",
            "IPPrefixLen": 16,
            "IPv6Gateway": "",
            "MacAddress": "02:42:ac:11:00:02",
            "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "NetworkID": "9b64dac18d77e0b57bb3341e9c698ae3d3e4ccc4c37bfb2f60d2bfbd66c8a663",
                    "EndpointID": "388cdde6165fff96fd7d559b44157fcc7b2328e09e7279db9214bd10fbc94d29",
                    "Gateway": "172.17.0.1",
                    "IPAddress": "172.17.0.2",
                    "IPPrefixLen": 16,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "MacAddress": "02:42:ac:11:00:02",
                    "DriverOpts": null
                }
            }
        }
    }
]
root@ubuntu-virtual-machine:~# 
root@ubuntu-virtual-machine:~# 
root@ubuntu-virtual-machine:~# docker ps |grep gbase
a11022491cf5   shihd/gbase8a:1.0   "sh start.sh"   6 minutes ago   Up 6 minutes   0.0.0.0:5258->5258/tcp, :::5258->5258/tcp   gbase8a
root@ubuntu-virtual-machine:~# 
