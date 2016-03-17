# DevStack Notes

* http://docs.openstack.org/developer/devstack/

* A successful `.stack.sh` results in something like the following.
    ```
This is your host IP address: 192.168.122.97
This is your host IPv6 address: ::1
Horizon is now available at http://192.168.122.97/dashboard
Keystone is serving at http://192.168.122.97:5000/
The default users are: admin and demo
The password: 123456
    ```

* How do I turn on database query logging in DevStack?

    ```
$ cat /home/diana/devstack/local.conf

...

[[local|localrc]]
DATABASE_QUERY_LOGGING=True

    ```

    This will log any queries taking longer than 0 seconds to the slow query log:`/var/log/mariadb/mariadb-slow.log`. 

* How do I turn on database query logging for Nova in DevStack?

    ```
$ cat /home/diana/devstack/local.conf

...

[[post-config|$NOVA_CONF]]
[database]
connection_debug=50
    ```

    This will turn on SQLAlchemy logging in `/opt/stack/logs/`.

* How do you use the Nova client Python API to explore a running DevStack sandbox?
    - http://docs.openstack.org/developer/python-novaclient/api.html
    ```
[diana@localhost ~]$ python
>>> from novaclient import client
>>> nova_client = client.Client('2.0', 'admin', '123456', 'admin', 'http://192.168.122.55:5000/v2.0')
>>> nova_client.flavors.list()
[
<Flavor: m1.tiny>,
<Flavor: m1.small>,
<Flavor: m1.medium>,
...
]
    ```

- What's in your simple DevStack setup? Note: `./stack.sh` takes me about 18 minutes.
    ```
$ git clone https://git.openstack.org/openstack-dev/devstack
$ cd devstack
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
$ . openrc admin demo
$ nova list
    ```
- How do I setup a DevStack at a specific release rather than master?
    - Note that you'll probably need to use an older version of Fedora too.

    ```
$ git clone https://git.openstack.org/openstack-dev/devstack
$ cd devstack
$ git checkout stable/kilo

update local.conf

$ time ./stack.sh
$ . openrc admin demo
$ nova list
    ```
- What version of Fedora do I need for each stable release of DevStack?
  - Libery: Fedora 21 & Fedora 22 - [stask.sh](https://github.com/openstack-dev/devstack/blob/cbcce857c8eae3ec2579152c8d38e159bce0452b/stack.sh#L172)
  - Kilo: Fedora 20 & Fedora 21 - [stask.sh](https://github.com/openstack-dev/devstack/blob/b37ae29fe35f61fafb123fd38382ad7e52e99bb5/stack.sh#L176)
  - Juno: Fedora 19 & Fedora 20 - [stask.sh](https://github.com/openstack-dev/devstack/blob/6f91538d1dce400e7fe14528a62682e4555be514/stack.sh#L95)

* How do I enable the metadata service in devstack?