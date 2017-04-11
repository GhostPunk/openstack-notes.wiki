* [virthost] `ifconfig`
  - http://paste.openstack.org/show/606167/
* [host] `virsh dumpxml` (before `<cpu mode='host-passthrough'/>` change)
  - http://paste.openstack.org/show/606168/
* SSH keys
```
[diana@localhost ~]$ VIRTHOST=192.168.122.220
[diana@localhost ~]$ ssh-copy-id root@$VIRTHOST
[diana@localhost ~]$ ssh root@$VIRTHOST uname -a
Linux tripleo 3.10.0-514.el7.x86_64 #1 SMP Tue Nov 22 16:42:41 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux
```
* Grab fresh copy of `quickstart.sh`
```
[diana@localhost ~]$ mv quickstart.sh quickstart.sh.bak
[diana@localhost ~]$ wget https://raw.githubusercontent.com/openstack/tripleo-quickstart/master/quickstart.sh
[diana@localhost ~]$     bash quickstart.sh --install-deps
Nothing to do.
```
* Run the quickstart again
```
[diana@localhost ~]$ mv .quickstart .quickstart-bak
[diana@localhost ~]$ time bash quickstart.sh --tags all $VIRTHOST
```
* Failed after an hour
```
TASK [undercloud-deploy : Install the undercloud] ******************************
task path: /home/diana/.quickstart/usr/local/share/ansible/roles/undercloud-deploy/tasks/install-undercloud.yml:15
Tuesday 11 April 2017  10:45:49 -0400 (0:00:08.416)       0:22:01.327 ********* 
fatal: [undercloud]: FAILED! => {"changed": true, "cmd": "set -o pipefail && /home/stack/undercloud-install.sh 2>&1 | awk '{ print strftime(\"%Y-%m-%d %H:%M:%S |\"), $0; fflush(); }' > /home/stack/undercloud_install.log", "delta": "0:36:22.629249", "end": "2017-04-11 15:22:16.806623", "failed": true, "rc": 1, "start": "2017-04-11 14:45:54.177374", "stderr": "", "stdout": "", "stdout_lines": [], "warnings": []}

PLAY RECAP *********************************************************************
192.168.122.220            : ok=124  changed=54   unreachable=0    failed=0   
localhost                  : ok=18   changed=8    unreachable=0    failed=0   
undercloud                 : ok=5    changed=4    unreachable=0    failed=1   

Tuesday 11 April 2017  11:22:17 -0400 (0:36:28.189)       0:58:29.516 ********* 
```
* SSH to the undercloud and look at the logs
```
[diana@localhost ~]$ ssh -F $HOME/.quickstart/ssh.config.ansible undercloud
[stack@undercloud ~]$ ls
instackenv.json                overcloud-full.initrd   quickstart-hieradata-overrides.yaml  undercloud-install.sh
ironic-python-agent.initramfs  overcloud-full.qcow2    undercloud.conf                      undercloud-passwords.conf
ironic-python-agent.kernel     overcloud-full.vmlinuz  undercloud_install.log
```

```
[stack@undercloud ~]$ tail -n 100 undercloud_install.log
...
2017-04-11 15:22:16 | + rc=6
2017-04-11 15:22:16 | + set -e
2017-04-11 15:22:16 | + echo 'puppet apply exited with exit code 6'
2017-04-11 15:22:16 | puppet apply exited with exit code 6
2017-04-11 15:22:16 | + '[' 6 '!=' 2 -a 6 '!=' 0 ']'
2017-04-11 15:22:16 | + exit 6
2017-04-11 15:22:16 | [2017-04-11 15:22:16,642] (os-refresh-config) [ERROR] during configure phase. [Command '['dib-run-parts', '/usr/libexec/os-refresh-config/configure.d']' returned non-zero exit status 1]
2017-04-11 15:22:16 | 
2017-04-11 15:22:16 | [2017-04-11 15:22:16,643] (os-refresh-config) [ERROR] Aborting...
2017-04-11 15:22:16 | Traceback (most recent call last):
2017-04-11 15:22:16 |   File "<string>", line 1, in <module>
2017-04-11 15:22:16 |   File "/usr/lib/python2.7/site-packages/instack_undercloud/undercloud.py", line 1214, in install
2017-04-11 15:22:16 |     _run_orc(instack_env)
2017-04-11 15:22:16 |   File "/usr/lib/python2.7/site-packages/instack_undercloud/undercloud.py", line 1003, in _run_orc
2017-04-11 15:22:16 |     _run_live_command(args, instack_env, 'os-refresh-config')
2017-04-11 15:22:16 |   File "/usr/lib/python2.7/site-packages/instack_undercloud/undercloud.py", line 519, in _run_live_command
2017-04-11 15:22:16 |     raise RuntimeError('%s failed. See log for details.' % name)
2017-04-11 15:22:16 | RuntimeError: os-refresh-config failed. See log for details.
2017-04-11 15:22:16 | Command 'instack-install-undercloud' returned non-zero exit status 1
```

* What other errors are there?

```
[stack@undercloud ~]$ grep -i error undercloud_install.log
2017-04-11 14:50:47 | 2017-04-11 14:50:47 - Error: Execution of '/bin/yum -d 0 -e 0 -y install openstack-tripleo-ui' returned 1: Error downloading packages:
2017-04-11 14:50:47 | 2017-04-11 14:50:47 - Error: /Stage[main]/Tripleo::Profile::Base::Ui/Package[openstack-tripleo-ui]/ensure: change from absent to present failed: Execution of '/bin/yum -d 0 -e 0 -y install openstack-tripleo-ui' returned 1: Error downloading packages:
2017-04-11 14:50:50 | 2017-04-11 14:50:50 - Notice: /Stage[main]/Ceilometer::Agent::Notification/Ceilometer_config[notification/ack_on_event_error]/ensure: created
2017-04-11 15:02:45 | 2017-04-11 15:02:45 - Error: Cannot create /var/www/openstack-tripleo-ui/dist; parent directory /var/www/openstack-tripleo-ui does not exist
2017-04-11 15:02:45 | 2017-04-11 15:02:45 - Error: /Stage[main]/Tripleo::Ui/Apache::Vhost[tripleo-ui]/File[/var/www/openstack-tripleo-ui/dist]/ensure: change from absent to directory failed: Cannot create /var/www/openstack-tripleo-ui/dist; parent directory /var/www/openstack-tripleo-ui does not exist
2017-04-11 15:04:09 | 2017-04-11 15:04:09 - Error: /Stage[main]/Keystone::Db::Sync/Exec[keystone-manage db_sync]: Failed to call refresh: keystone-manage  db_sync returned 1 instead of one of [0]
2017-04-11 15:04:09 | 2017-04-11 15:04:09 - Error: /Stage[main]/Keystone::Db::Sync/Exec[keystone-manage db_sync]: keystone-manage  db_sync returned 1 instead of one of [0]
2017-04-11 15:07:08 | 2017-04-11 15:07:08 - Error: Could not prefetch keystone_service provider 'openstack': Execution of '/bin/openstack service list --quiet --format csv --long' returned 1: Unable to establish connection to http://192.168.24.1:35357/v3/services: HTTPConnectionPool(host='192.168.24.1', port=35357): Max retries exceeded with url: /v3/services (Caused by NewConnectionError('<requests.packages.urllib3.connection.HTTPConnection object at 0x3898690>: Failed to establish a new connection: [Errno 111] Connection refused',)) (tried 25, for a total of 170 seconds)
2017-04-11 15:09:59 | 2017-04-11 15:09:59 - Error: Could not prefetch keystone_role provider 'openstack': Execution of '/bin/openstack role list --quiet --format csv' returned 1: Unable to establish connection to http://192.168.24.1:35357/v3/roles: HTTPConnectionPool(host='192.168.24.1', port=35357): Max retries exceeded with url: /v3/roles (Caused by NewConnectionError('<requests.packages.urllib3.connection.HTTPConnection object at 0x37e5e10>: Failed to establish a new connection: [Errno 111] Connection refused',)) (tried 24, for a total of 170 seconds)
2017-04-11 15:12:57 | 2017-04-11 15:12:57 - Error: Could not prefetch keystone_endpoint provider 'openstack': Execution of '/bin/openstack endpoint list --quiet --format csv' returned 1: Unable to establish connection to http://192.168.24.1:35357/v3/endpoints: HTTPConnectionPool(host='192.168.24.1', port=35357): Max retries exceeded with url: /v3/endpoints (Caused by NewConnectionError('<requests.packages.urllib3.connection.HTTPConnection object at 0x3993e10>: Failed to establish a new connection: [Errno 111] Connection refused',)) (tried 25, for a total of 170 seconds)
2017-04-11 15:14:40 | 2017-04-11 15:14:40 - Notice: /Stage[main]/Neutron::Db::Sync/Exec[neutron-db-sync]/returns:     packet.check_error()
2017-04-11 15:14:40 | 2017-04-11 15:14:40 - Notice: /Stage[main]/Neutron::Db::Sync/Exec[neutron-db-sync]/returns:   File "/usr/lib/python2.7/site-packages/pymysql/connections.py", line 393, in check_error
2017-04-11 15:14:40 | 2017-04-11 15:14:40 - Notice: /Stage[main]/Neutron::Db::Sync/Exec[neutron-db-sync]/returns:     raise errorclass(errno, errval)
2017-04-11 15:14:40 | 2017-04-11 15:14:40 - Notice: /Stage[main]/Neutron::Db::Sync/Exec[neutron-db-sync]/returns: sqlalchemy.exc.OperationalError: (pymysql.err.OperationalError) (1045, u"Access denied for user 'neutron'@'192.168.24.1' (using password: YES)")
2017-04-11 15:14:40 | 2017-04-11 15:14:40 - Error: /Stage[main]/Neutron::Db::Sync/Exec[neutron-db-sync]: Failed to call refresh: neutron-db-manage --config-file /etc/neutron/neutron.conf --config-file /etc/neutron/plugin.ini upgrade heads returned 1 instead of one of [0]
2017-04-11 15:14:40 | 2017-04-11 15:14:40 - Error: /Stage[main]/Neutron::Db::Sync/Exec[neutron-db-sync]: neutron-db-manage --config-file /etc/neutron/neutron.conf --config-file /etc/neutron/plugin.ini upgrade heads returned 1 instead of one of [0]
2017-04-11 15:17:34 | 2017-04-11 15:17:34 - Error: Could not prefetch keystone_tenant provider 'openstack': Execution of '/bin/openstack project list --quiet --format csv --long' returned 1: Unable to establish connection to http://192.168.24.1:35357/v3/projects: HTTPConnectionPool(host='192.168.24.1', port=35357): Max retries exceeded with url: /v3/projects (Caused by NewConnectionError('<requests.packages.urllib3.connection.HTTPConnection object at 0x328da10>: Failed to establish a new connection: [Errno 111] Connection refused',)) (tried 24, for a total of 170 seconds)
2017-04-11 15:20:47 | 2017-04-11 15:20:47 - Error: Could not prefetch keystone_domain provider 'openstack': Execution of '/bin/openstack domain list --quiet --format csv' returned 1: Unable to establish connection to http://192.168.24.1:35357/v3/domains: HTTPConnectionPool(host='192.168.24.1', port=35357): Max retries exceeded with url: /v3/domains (Caused by NewConnectionError('<requests.packages.urllib3.connection.HTTPConnection object at 0x413a610>: Failed to establish a new connection: [Errno 111] Connection refused',)) (tried 25, for a total of 170 seconds)
2017-04-11 15:22:01 | 2017-04-11 15:22:01 - Notice: /Stage[main]/Heat::Db::Sync/Exec[heat-dbsync]/returns: ERROR: (pymysql.err.OperationalError) (1045, u"Access denied for user 'heat'@'192.168.24.1' (using password: YES)")
2017-04-11 15:22:01 | 2017-04-11 15:22:01 - Error: /Stage[main]/Heat::Db::Sync/Exec[heat-dbsync]: Failed to call refresh: heat-manage --config-file /etc/heat/heat.conf db_sync returned 1 instead of one of [0]
2017-04-11 15:22:01 | 2017-04-11 15:22:01 - Error: /Stage[main]/Heat::Db::Sync/Exec[heat-dbsync]: heat-manage --config-file /etc/heat/heat.conf db_sync returned 1 instead of one of [0]
2017-04-11 15:22:16 | [2017-04-11 15:22:16,642] (os-refresh-config) [ERROR] during configure phase. [Command '['dib-run-parts', '/usr/libexec/os-refresh-config/configure.d']' returned non-zero exit status 1]
2017-04-11 15:22:16 | [2017-04-11 15:22:16,643] (os-refresh-config) [ERROR] Aborting...
2017-04-11 15:22:16 |     raise RuntimeError('%s failed. See log for details.' % name)
2017-04-11 15:22:16 | RuntimeError: os-refresh-config failed. See log for details.
```