```
[root@tripleo ~]# su stack
[stack@tripleo root]$ virsh list
 Id    Name                           State
----------------------------------------------------
 1     undercloud                     running
 6     compute_0                      running
 7     control_0                      running
```

```
[stack@tripleo root]$ df -h
Filesystem                   Size  Used Avail Use% Mounted on
/dev/mapper/cl_tripleo-root   50G  7.3G   43G  15% /
devtmpfs                      18G     0   18G   0% /dev
tmpfs                         18G  152K   18G   1% /dev/shm
tmpfs                         18G   41M   18G   1% /run
tmpfs                         18G     0   18G   0% /sys/fs/cgroup
/dev/mapper/cl_tripleo-home  332G   34G  298G  11% /home
/dev/vda1                   1014M  174M  841M  18% /boot
tmpfs                        3.6G  4.0K  3.6G   1% /run/user/42
tmpfs                        3.6G   16K  3.6G   1% /run/user/1000
tmpfs                        3.6G   52K  3.6G   1% /run/user/1001
```

```
[stack@tripleo root]$ ifconfig
brext: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.23.1  netmask 255.255.255.0  broadcast 192.168.23.255
        ether 52:54:00:e4:a7:10  txqueuelen 1000  (Ethernet)
        RX packets 167510  bytes 18735602 (17.8 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 171929  bytes 210634987 (200.8 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

brovc: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        ether 52:54:00:b2:09:ae  txqueuelen 1000  (Ethernet)
        RX packets 519584  bytes 20792856 (19.8 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.122.151  netmask 255.255.255.0  broadcast 192.168.122.255
        inet6 fe80::740a:d9c9:8eeb:6a54  prefixlen 64  scopeid 0x20<link>
        ether 52:54:00:1f:f2:5a  txqueuelen 1000  (Ethernet)
        RX packets 947670  bytes 3064654948 (2.8 GiB)
        RX errors 0  dropped 6  overruns 0  frame 0
        TX packets 726616  bytes 52362815 (49.9 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1  (Local Loopback)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

tap0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::fcaa:bdff:fed5:4e9  prefixlen 64  scopeid 0x20<link>
        ether fe:aa:bd:d5:04:e9  txqueuelen 1000  (Ethernet)
        RX packets 167510  bytes 21080742 (20.1 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 171932  bytes 210634895 (200.8 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

tap1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::fcd0:55ff:fecb:1b3b  prefixlen 64  scopeid 0x20<link>
        ether fe:d0:55:cb:1b:3b  txqueuelen 1000  (Ethernet)
        RX packets 1446839  bytes 12510963182 (11.6 GiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 1277783  bytes 125600724 (119.7 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

tap2: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::fc87:f0ff:fee0:d020  prefixlen 64  scopeid 0x20<link>
        ether fe:87:f0:e0:d0:20  txqueuelen 1000  (Ethernet)
        RX packets 640544  bytes 106083919 (101.1 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 1125430  bytes 320266546 (305.4 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

tap3: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::fce1:39ff:fe73:1558  prefixlen 64  scopeid 0x20<link>
        ether fe:e1:39:73:15:58  txqueuelen 1000  (Ethernet)
        RX packets 1027505  bytes 115060859 (109.7 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 754497  bytes 428438285 (408.5 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

virbr0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 192.168.124.1  netmask 255.255.255.0  broadcast 192.168.124.255
        ether 52:54:00:1a:0b:b1  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```