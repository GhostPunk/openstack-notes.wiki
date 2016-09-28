* Setting up devstack snapshots (pre-stack, post-stack, etc) for testing on my new machine
  - Newton & [Fedora 24](https://dl.fedoraproject.org/pub/fedora/linux/releases/24/Workstation/x86_64/iso/)
    - master really since there is no stable/newton for devstack yet
  - Mitaka & [Fedora 23](https://dl.fedoraproject.org/pub/fedora/linux/releases/23/Workstation/x86_64/iso/)
  - Liberty & [Fedora 22](https://archives.fedoraproject.org/pub/archive/fedora/linux/releases/22/Workstation/x86_64/iso/)
  - Kilo & [Fedora 21](https://archives.fedoraproject.org/pub/archive/fedora/linux/releases/21/Workstation/x86_64/iso/)

* Each VM:
   - CPUs: 4
   - Memory: 8GB
   - Storage: 80GB

* Snapshot `clean-os` after each install

* Snapshot `post-update` after `sudo dnf update`

* Snapshot `devstack-<stable>` after each stack
  - Hit this on Fedora 23 & stable/mitaka: [pip install fails when using constraints on keystone](https://bugs.launchpad.net/devstack/+bug/1542545)

```
$ git clone https://git.openstack.org/openstack-dev/devstack
$ cd devstack
$ git checkout stable/kilo

-----> create local.conf

$ cat local.conf 
[[local|localrc]]
DEST=/opt/stack/
LOGDIR=$DEST/logs
LOGFILE=$LOGDIR/stack.sh.log
RABBIT_PASSWORD=123456
MYSQL_PASSWORD=123456
SERVICE_TOKEN=123456
SERVICE_PASSWORD=123456
ADMIN_PASSWORD=123456
DATABASE_QUERY_LOGGING=True

[[post-config|$NOVA_CONF]]
[database]
connection_debug=50

$ time ./stack.sh

```

* Liberty & Fedora 22 devstack
```
This is your host IP address: 192.168.122.209
This is your host IPv6 address: ::1
Horizon is now available at http://192.168.122.209/dashboard
Keystone is serving at http://192.168.122.209:5000/
The default users are: admin and demo
The password: 123456

real	32m46.121s
user	21m30.183s
sys	2m14.384s
```

* Host

```
[diana@localhost images]$ pwd
/home/diana/images
[diana@localhost images]$ ls -lah
total 24G
drwxrwxr-x.  2 diana diana 4.0K Sep 22 21:26 .
drwx--x---+ 20 diana diana 4.0K Sep 22 21:13 ..
-rw-------.  1 qemu  qemu   82G Sep 22 21:34 fedora21.qcow2
-rw-------.  1 qemu  qemu   82G Sep 22 21:34 fedora22.qcow2
-rw-------.  1 qemu  qemu   81G Sep 22 21:35 fedora23.qcow2
-rw-------.  1 qemu  qemu   81G Sep 22 21:35 fedora24.qcow2
```
