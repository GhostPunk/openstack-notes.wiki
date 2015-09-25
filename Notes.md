# DevStack

* http://docs.openstack.org/developer/devstack/

* How do I turn on database query logging in DevStack?

    ```
$ pwd
/home/diana/devstack
$ cat local.conf 

...

[[local|localrc]]
DATABASE_QUERY_LOGGING=True

    ```

    This will log any queries taking longer than 0 seconds to the slow query log:`/var/log/mariadb/mariadb-slow.log`. 

* How do I turn on database logging for Nova in DevStack?

    ```
$ pwd
/home/diana/devstack
$ cat local.conf 

...

[[post-config|$NOVA_CONF]]
[DEFAULT]
[database]
connection_debug=50
    ```

    This will turn on SQLAlchemy logging in `/opt/stack/logs/`.