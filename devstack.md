# DevStack Notes

* http://docs.openstack.org/developer/devstack/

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
- How do I setup a DevStack at a specific version rather than master?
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

GLANCE_BRANCH=stable/kilo
HORIZON_BRANCH=stable/kilo
KEYSTONE_BRANCH=stable/kilo
NOVA_BRANCH=stable/kilo
GLANCE_BRANCH=stable/kilo
NEUTRON_BRANCH=stable/kilo
SWIFT_BRANCH=stable/kilo

[[post-config|$NOVA_CONF]]
[database]
connection_debug=50
$ time ./stack.sh
$ . openrc admin demo
$ nova list
    ```