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