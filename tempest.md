* Running tempest locally for the first time
```
$ cd envs/
$ virtualenv tempest
$ source tempest/bin/activate
$ cd workspace/
$ git clone http://git.openstack.org/openstack/tempest
$ pip install tempest/
$ tempest init cloud-01
$ cd cloud-01/
$ ostestr --regex '(?!.*\[.*\bslow\b.*\])(^tempest\.(api|scenario))'

======
Totals
======
Ran: 326 tests in 6.0000 sec.
 - Passed: 0
 - Skipped: 90
 - Expected Fail: 0
 - Unexpected Success: 0
 - Failed: 236
Sum of execute time for each test: 0.0000 sec.
```

* Error:

```
    Traceback (most recent call last):
      File "/Users/diana/envs/tempest/lib/python2.7/site-packages/tempest/test.py", line 279, in setUpClass
        six.reraise(etype, value, trace)
      File "/Users/diana/envs/tempest/lib/python2.7/site-packages/tempest/test.py", line 267, in setUpClass
        cls.setup_credentials()
      File "/Users/diana/envs/tempest/lib/python2.7/site-packages/tempest/test.py", line 367, in setup_credentials
        credential_type=credentials_type)
      File "/Users/diana/envs/tempest/lib/python2.7/site-packages/tempest/test.py", line 525, in get_client_manager
        cred_provider = cls._get_credentials_provider()
      File "/Users/diana/envs/tempest/lib/python2.7/site-packages/tempest/test.py", line 503, in _get_credentials_provider
        identity_version=cls.get_identity_version())
      File "/Users/diana/envs/tempest/lib/python2.7/site-packages/tempest/common/credentials_factory.py", line 77, in get_credentials_provider
        fill_in=True, identity_version=identity_version)
      File "/Users/diana/envs/tempest/lib/python2.7/site-packages/tempest/common/credentials_factory.py", line 185, in get_configured_admin_credentials
        identity_version=identity_version, **params)
      File "/Users/diana/envs/tempest/lib/python2.7/site-packages/tempest/common/credentials_factory.py", line 218, in get_credentials
        **params)
      File "/Users/diana/envs/tempest/lib/python2.7/site-packages/tempest/lib/auth.py", line 637, in get_credentials
        ca_certs=ca_certs, trace_requests=trace_requests)
      File "/Users/diana/envs/tempest/lib/python2.7/site-packages/tempest/lib/auth.py", line 264, in __init__
        super(KeystoneAuthProvider, self).__init__(credentials, scope)
      File "/Users/diana/envs/tempest/lib/python2.7/site-packages/tempest/lib/auth.py", line 93, in __init__
        raise exceptions.InvalidCredentials(message)
    tempest.lib.exceptions.InvalidCredentials: Invalid Credentials
    Details: Credentials are: {'username': None, 'project_name': None, 'user_id': None, 'tenant_name': None, 'tenant_id': None, 'project_id': None} Password is not defined.
    
```

* Copy the sample over? Nope
```
(tempest) diana:cloud-01 diana$ cp etc/tempest.conf etc/tempest.conf.bak
(tempest) diana:cloud-01 diana$ cp etc/tempest.conf.sample etc/tempest.conf
(tempest) diana:cloud-01 diana$ ostestr --regex '(?!.*\[.*\bslow\b.*\])(^tempest\.(api|scenario))'

======
Totals
======
Ran: 326 tests in 6.0000 sec.
 - Passed: 0
 - Skipped: 90
 - Expected Fail: 0
 - Unexpected Success: 0
 - Failed: 236
Sum of execute time for each test: 0.0000 sec.
```

* `#openstack-qa` suggested I try here next:
 - http://docs.openstack.org/developer/tempest/configuration.html#tempest-configuration

* Oh! Something like this might be the easiest way:
 - http://www.rushiagr.com/blog/2013/03/20/openstack-tempest-quick-start-with-devstack/
 - http://blog.coolsvap.net/2014/04/28/writing-my-first-openstack-tempest-test-case/

* Links
  - OpenStack QA - Walkthrough of Processes, Tools, and Code:
    - https://docs.google.com/presentation/d/1M3XhAco_0u7NZQn3Gz53z9VOHHrkQBzEs5gt43ZvhOc/edit?usp=sharing

* Example tests to model image backend tests after:
  - https://github.com/openstack/tempest/blob/534a8dc60dfef116156b8f9ee60071a9bf4e4f90/tempest/scenario/test_volume_boot_pattern.py#L112
 - https://github.com/openstack/tempest/blob/4982cde29f2ea5c8a87f2c958a3d800c63ef89bc/tempest/scenario/test_server_advanced_ops.py#L54


* TODO:
The `tempest-configuration` link is broken (points to https://github.com/openstack/tempest#id3) on https://github.com/openstack/tempest
```
Detailed configuration of Tempest is beyond the scope of this
document see :ref:`tempest-configuration` for more details on configuring
Tempest. The etc/tempest.conf.sample attempts to be a self-documenting version
of the configuration.
```

* On a VM with DevStack:

```
This is your host IP address: 192.168.122.82
This is your host IPv6 address: ::1
Horizon is now available at http://192.168.122.82/dashboard
Keystone is serving at http://192.168.122.82:5000/
The default users are: admin and demo
The password: 123456

$ cd envs/
$ virtualenv tempest
$ source tempest/bin/activate
$ cd workspace/
$ git clone http://git.openstack.org/openstack/tempest
$ pip install tempest/
$ tempest init cloud-01
$ cd cloud-01/
```

```
$ cat etc/tempest.conf
[DEFAULT]
log_dir = /home/diana/cloud-01/logs
log_file = tempest.log

[oslo_concurrency]
lock_path = /home/diana/cloud-01/tempest_lock
```

```
$ cp etc/tempest.conf etc/tempest.conf.bak
$ cp /opt/stack/tempest/etc/tempest.conf etc/tempest.conf
$ cat etc/tempest.conf

[DEFAULT]
debug = True
log_file = tempest.log
use_stderr = False
use_syslog = False

[oslo_concurrency]
lock_path = /opt/stack/data/tempest

[compute]
fixed_network_name = private
ssh_connect_method = floating
flavor_ref_alt = 84
flavor_ref = 42
image_alt_ssh_user = cirros
image_ref_alt = ec3cbb5e-0ce8-4faa-96bd-cfa385122d9a
image_ref = ec3cbb5e-0ce8-4faa-96bd-cfa385122d9a
ssh_user = cirros
build_timeout = 196

[volume]
build_timeout = 196

[identity]
auth_version = v2
uri_v3 = http://192.168.122.82:5000/v3
uri = http://192.168.122.82:5000/v2.0/

[auth]
use_dynamic_credentials = True
tempest_roles = Member
admin_domain_name = Default
admin_tenant_id = 162df2e9319041029c8886f07911e9c7
admin_tenant_name = admin
admin_password = 123456
admin_username = admin

[image-feature-enabled]
deactivate_image = True

[validation]
network_for_ssh = private
image_ssh_user = cirros
ssh_timeout = 196
ip_version_for_ssh = 4
run_validation = False
connect_method = floating

[compute-feature-enabled]
api_extensions = all
allow_duplicate_networks = True
attach_encrypted_volume = True
live_migrate_paused_instances = True
preserve_ports = True
block_migration_for_live_migration = False
change_password = False
live_migration = False
resize = True
max_microversion = latest

[network]
default_network = 10.0.0.0/24
public_router_id = 
public_network_id = 
tenant_networks_reachable = false
api_version = 2.0

[network-feature-enabled]
api_extensions = all
ipv6_subnet_attributes = True
ipv6 = True

[scenario]
large_ops_number = 0
img_file = cirros-0.3.4-x86_64-disk.img
aki_img_file = cirros-0.3.4-x86_64-vmlinuz
ari_img_file = cirros-0.3.4-x86_64-initrd
ami_img_file = cirros-0.3.4-x86_64-blank.img
img_dir = /home/diana/devstack/files/images/cirros-0.3.4-x86_64-uec

[telemetry-feature-enabled]
events = True

[volume-feature-enabled]
api_extensions = all
backup = False
volume_services = True
incremental_backup_force = True

[dashboard]
dashboard_url = http://192.168.122.82/

[cli]
cli_dir = /usr/bin

[service_available]
trove = False
ironic = False
sahara = False
horizon = True
ceilometer = False
heat = False
swift = False
cinder = True
neutron = False
nova = True
glance = True
key = True

[object-storage-feature-enabled]
discoverable_apis = all
```

```
$ ostestr --regex '(?!.*\[.*\bslow\b.*\])(^tempest\.(api|scenario))'

======
Totals
======
Ran: 1148 tests in 3872.0000 sec.
 - Passed: 1008
 - Skipped: 137
 - Expected Fail: 0
 - Unexpected Success: 0
 - Failed: 3
Sum of execute time for each test: 6793.8867 sec.
```

* The failing test logs: http://pastebin.com/vaTk0cUE

```
tempest.api.compute.admin.test_migrations.MigrationsAdminTest.test_resize_server_revert_deleted_flavor[id-33f1fec3-ba18-4470-8e4e-1d888e7c3593]

tempest.api.compute.certificates.test_certificates.CertificatesV2TestJSON.test_create_root_certificate[id-c070a441-b08e-447e-a733-905909535b1b]

tempest.api.compute.certificates.test_certificates.CertificatesV2TestJSON.test_get_root_certificate[id-3ac273d0-92d2-4632-bdfc-afbc21d4606c]
```

* Running a single test:

```
(tempest) [diana@localhost cloud-01]$ time testr run tempest.api.compute.admin.test_servers.ServersAdminTestJSON.test_rebuild_server_in_error_state
running=OS_STDOUT_CAPTURE=${OS_STDOUT_CAPTURE:-1} \
OS_STDERR_CAPTURE=${OS_STDERR_CAPTURE:-1} \
OS_TEST_TIMEOUT=${OS_TEST_TIMEOUT:-500} \
${PYTHON:-python} -m subunit.run discover -t /home/diana/envs/tempest/lib/python2.7/site-packages/tempest /home/diana/envs/tempest/lib/python2.7/site-packages/tempest/test_discover --list 
running=OS_STDOUT_CAPTURE=${OS_STDOUT_CAPTURE:-1} \
OS_STDERR_CAPTURE=${OS_STDERR_CAPTURE:-1} \
OS_TEST_TIMEOUT=${OS_TEST_TIMEOUT:-500} \
${PYTHON:-python} -m subunit.run discover -t /home/diana/envs/tempest/lib/python2.7/site-packages/tempest /home/diana/envs/tempest/lib/python2.7/site-packages/tempest/test_discover  --load-list /tmp/tmpw4kxBt
Ran 1 tests in 54.509s (+24.539s)
PASSED (id=7)

real	1m3.279s
user	0m2.422s
sys	0m0.283s
```

* Manually on DevStack first:

```
$ nova list
+--------------------------------------+------------+--------+------------+-------------+--------------------+
| ID                                   | Name       | Status | Task State | Power State | Networks           |
+--------------------------------------+------------+--------+------------+-------------+--------------------+
| 16451180-3336-4f78-a04f-aa97c43139c6 | instance-1 | ACTIVE | -          | Running     | private=10.0.0.111 |
| 75dc9c0b-b78e-475b-a039-f9b950fe83ed | instance-2 | ACTIVE | -          | Running     | private=10.0.0.112 |
| 4f234773-11fe-4f88-95c9-39e90b0cff7d | instance-3 | ACTIVE | -          | Running     | private=10.0.0.113 |
+--------------------------------------+------------+--------+------------+-------------+--------------------+

$ nova show 16451180-3336-4f78-a04f-aa97c43139c6
+--------------------------------------+----------------------------------------------------------------+
| Property                             | Value                                                          |
+--------------------------------------+----------------------------------------------------------------+
| OS-DCF:diskConfig                    | AUTO                                                           |
| OS-EXT-AZ:availability_zone          | nova                                                           |
| OS-EXT-SRV-ATTR:host                 | localhost.localdomain                                          |
| OS-EXT-SRV-ATTR:hostname             | instance-1                                                     |
| OS-EXT-SRV-ATTR:hypervisor_hostname  | localhost.localdomain                                          |
| OS-EXT-SRV-ATTR:instance_name        | instance-00000075                                              |
| OS-EXT-SRV-ATTR:kernel_id            | 08c625c9-e0d8-4197-bf13-e8ec3cbed615                           |
| OS-EXT-SRV-ATTR:launch_index         | 0                                                              |
| OS-EXT-SRV-ATTR:ramdisk_id           | 5e6b021a-2e7d-4193-a0c8-1c6fa298510d                           |
| OS-EXT-SRV-ATTR:reservation_id       | r-ty7lln6f                                                     |
| OS-EXT-SRV-ATTR:root_device_name     | /dev/vda                                                       |
| OS-EXT-SRV-ATTR:user_data            | -                                                              |
| OS-EXT-STS:power_state               | 1                                                              |
| OS-EXT-STS:task_state                | -                                                              |
| OS-EXT-STS:vm_state                  | active                                                         |
| OS-SRV-USG:launched_at               | 2016-04-20T09:45:39.000000                                     |
| OS-SRV-USG:terminated_at             | -                                                              |
| accessIPv4                           |                                                                |
| accessIPv6                           |                                                                |
| config_drive                         | True                                                           |
| created                              | 2016-04-20T09:45:32Z                                           |
| description                          | instance-1                                                     |
| flavor                               | m1.nano (42)                                                   |
| hostId                               | 11f262edbfd66aeac438df805e1c53edfb32d0dc451c05eb767c9dbd       |
| host_status                          | UP                                                             |
| id                                   | 16451180-3336-4f78-a04f-aa97c43139c6                           |
| image                                | cirros-0.3.4-x86_64-uec (ec3cbb5e-0ce8-4faa-96bd-cfa385122d9a) |
| key_name                             | -                                                              |
| locked                               | False                                                          |
| metadata                             | {}                                                             |
| name                                 | instance-1                                                     |
| os-extended-volumes:volumes_attached | []                                                             |
| private network                      | 10.0.0.111                                                     |
| progress                             | 0                                                              |
| security_groups                      | default                                                        |
| status                               | ACTIVE                                                         |
| tenant_id                            | 162df2e9319041029c8886f07911e9c7                               |
| updated                              | 2016-04-20T09:45:40Z                                           |
| user_id                              | d83e39dacfc549449c58987c3c99d379                               |
+--------------------------------------+----------------------------------------------------------------+

$ ls -lah /opt/stack/data/nova/instances/
total 36K
drwxr-xr-x. 8 diana root     4.0K Apr 20 04:49 .
drwxr-xr-x. 5 diana root     4.0K Apr 15 18:01 ..
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 04:45 16451180-3336-4f78-a04f-aa97c43139c6
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 04:49 4f234773-11fe-4f88-95c9-39e90b0cff7d
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 04:47 75dc9c0b-b78e-475b-a039-f9b950fe83ed
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 01:11 _base
-rw-rw-r--. 1 diana libvirtd   43 Apr 21 02:33 compute_nodes
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 01:11 locks
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 15 19:01 snapshots

$ ls -lah /opt/stack/data/nova/instances/_base/
total 33M
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 01:11 .
drwxr-xr-x. 8 diana root     4.0K Apr 20 04:49 ..
-rw-rw-r--. 1 qemu  qemu      24M Apr 21 02:33 04faffa97ef02f0459451a02b56cbac0090cef27
-rw-rw-r--. 1 diana libvirtd 4.8M Apr 21 02:33 2a8b2549de39c18ef6f7c895272708afb26a8918
-rw-rw-r--. 1 diana libvirtd 3.6M Apr 21 02:33 eba9647fc092586c584b809eb350f030751d9460

$ ls -lah /opt/stack/data/nova/instances/16451180-3336-4f78-a04f-aa97c43139c6/
total 20M
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 04:45 .
drwxr-xr-x. 8 diana root     4.0K Apr 20 04:49 ..
-rw-rw----. 1 qemu  qemu      20K Apr 20 04:45 console.log
-rw-r--r--. 1 qemu  qemu      11M Apr 21 02:54 disk
-rw-rw-r--. 1 qemu  qemu     422K Apr 20 04:45 disk.config
-rw-r--r--. 1 diana libvirtd  347 Apr 20 04:45 disk.info
-rw-rw-r--. 1 qemu  qemu     4.8M Apr 20 04:45 kernel
-rw-rw-r--. 1 diana libvirtd 3.0K Apr 20 04:45 libvirt.xml
-rw-rw-r--. 1 qemu  qemu     3.6M Apr 20 04:45 ramdisk

$ nova flavor-show m1.nano
+----------------------------+---------+
| Property                   | Value   |
+----------------------------+---------+
| OS-FLV-DISABLED:disabled   | False   |
| OS-FLV-EXT-DATA:ephemeral  | 0       |
| disk                       | 0       |
| extra_specs                | {}      |
| id                         | 42      |
| name                       | m1.nano |
| os-flavor-access:is_public | True    |
| ram                        | 64      |
| rxtx_factor                | 1.0     |
| swap                       |         |
| vcpus                      | 1       |
+----------------------------+---------+

$ nova flavor-show m1.tiny
+----------------------------+---------+
| Property                   | Value   |
+----------------------------+---------+
| OS-FLV-DISABLED:disabled   | False   |
| OS-FLV-EXT-DATA:ephemeral  | 0       |
| disk                       | 1       |
| extra_specs                | {}      |
| id                         | 1       |
| name                       | m1.tiny |
| os-flavor-access:is_public | True    |
| ram                        | 512     |
| rxtx_factor                | 1.0     |
| swap                       |         |
| vcpus                      | 1       |
+----------------------------+---------+

$ nova resize instance-1 m1.tiny --poll
Server resizing... 100% complete
Finished

$ nova show 16451180-3336-4f78-a04f-aa97c43139c6
+--------------------------------------+----------------------------------------------------------------+
| Property                             | Value                                                          |
+--------------------------------------+----------------------------------------------------------------+
| OS-DCF:diskConfig                    | AUTO                                                           |
| OS-EXT-AZ:availability_zone          | nova                                                           |
| OS-EXT-SRV-ATTR:host                 | localhost.localdomain                                          |
| OS-EXT-SRV-ATTR:hostname             | instance-1                                                     |
| OS-EXT-SRV-ATTR:hypervisor_hostname  | localhost.localdomain                                          |
| OS-EXT-SRV-ATTR:instance_name        | instance-00000075                                              |
| OS-EXT-SRV-ATTR:kernel_id            | 08c625c9-e0d8-4197-bf13-e8ec3cbed615                           |
| OS-EXT-SRV-ATTR:launch_index         | 0                                                              |
| OS-EXT-SRV-ATTR:ramdisk_id           | 5e6b021a-2e7d-4193-a0c8-1c6fa298510d                           |
| OS-EXT-SRV-ATTR:reservation_id       | r-ty7lln6f                                                     |
| OS-EXT-SRV-ATTR:root_device_name     | /dev/vda                                                       |
| OS-EXT-SRV-ATTR:user_data            | -                                                              |
| OS-EXT-STS:power_state               | 1                                                              |
| OS-EXT-STS:task_state                | -                                                              |
| OS-EXT-STS:vm_state                  | resized                                                        |
| OS-SRV-USG:launched_at               | 2016-04-21T08:29:32.000000                                     |
| OS-SRV-USG:terminated_at             | -                                                              |
| accessIPv4                           |                                                                |
| accessIPv6                           |                                                                |
| config_drive                         | True                                                           |
| created                              | 2016-04-20T09:45:32Z                                           |
| description                          | instance-1                                                     |
| flavor                               | m1.tiny (1)                                                    |
| hostId                               | 11f262edbfd66aeac438df805e1c53edfb32d0dc451c05eb767c9dbd       |
| host_status                          | UP                                                             |
| id                                   | 16451180-3336-4f78-a04f-aa97c43139c6                           |
| image                                | cirros-0.3.4-x86_64-uec (ec3cbb5e-0ce8-4faa-96bd-cfa385122d9a) |
| key_name                             | -                                                              |
| locked                               | False                                                          |
| metadata                             | {}                                                             |
| name                                 | instance-1                                                     |
| os-extended-volumes:volumes_attached | []                                                             |
| private network                      | 10.0.0.111                                                     |
| progress                             | 0                                                              |
| security_groups                      | default                                                        |
| status                               | VERIFY_RESIZE                                                  |
| tenant_id                            | 162df2e9319041029c8886f07911e9c7                               |
| updated                              | 2016-04-21T08:29:32Z                                           |
| user_id                              | d83e39dacfc549449c58987c3c99d379                               |
+--------------------------------------+----------------------------------------------------------------+

==========> cirros guest (before & after resize)

$ df -h
Filesystem                Size      Used Available Use% Mounted on
/dev                     21.2M         0     21.2M   0% /dev
/dev/vda                 23.2M      9.6M     12.4M  44% /
tmpfs                    24.8M         0     24.8M   0% /dev/shm
tmpfs                   200.0K    108.0K     92.0K  54% /run

$ ssh cirros@10.0.0.111
cirros@10.0.0.111's password: 

$ df -h
Filesystem                Size      Used Available Use% Mounted on
/dev                    242.2M         0    242.2M   0% /dev
/dev/vda                 23.2M      9.6M     12.4M  44% /
tmpfs                   245.8M         0    245.8M   0% /dev/shm
tmpfs                   200.0K    104.0K     96.0K  52% /run

<==========

$ ls -lah /opt/stack/data/nova/instances/_base/
total 33M
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 01:11 .
drwxr-xr-x. 9 diana root     4.0K Apr 21 03:29 ..
-rw-rw-r--. 1 qemu  qemu      24M Apr 21 03:15 04faffa97ef02f0459451a02b56cbac0090cef27
-rw-rw-r--. 1 diana libvirtd 4.8M Apr 21 03:29 2a8b2549de39c18ef6f7c895272708afb26a8918
-rw-rw-r--. 1 diana libvirtd 3.6M Apr 21 03:29 eba9647fc092586c584b809eb350f030751d9460

$ ls -lah /opt/stack/data/nova/instances       
total 40K
drwxr-xr-x. 9 diana root     4.0K Apr 21 03:29 .
drwxr-xr-x. 5 diana root     4.0K Apr 15 18:01 ..
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 21 03:29 16451180-3336-4f78-a04f-aa97c43139c6
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 04:45 16451180-3336-4f78-a04f-aa97c43139c6_resize
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 04:49 4f234773-11fe-4f88-95c9-39e90b0cff7d
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 04:47 75dc9c0b-b78e-475b-a039-f9b950fe83ed
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 01:11 _base
-rw-rw-r--. 1 diana libvirtd   42 Apr 21 03:15 compute_nodes
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 01:11 locks
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 15 19:01 snapshots

$ ls -lah /opt/stack/data/nova/instances/16451180-3336-4f78-a04f-aa97c43139c6_resize/
total 20M
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 04:45 .
drwxr-xr-x. 9 diana root     4.0K Apr 21 03:29 ..
-rw-rw----. 1 root  root      20K Apr 21 03:29 console.log
-rw-r--r--. 1 root  root      11M Apr 21 03:29 disk
-rw-rw-r--. 1 qemu  qemu     422K Apr 20 04:45 disk.config
-rw-r--r--. 1 diana libvirtd  347 Apr 20 04:45 disk.info
-rw-rw-r--. 1 qemu  qemu     4.8M Apr 20 04:45 kernel
-rw-rw-r--. 1 diana libvirtd 3.0K Apr 20 04:45 libvirt.xml
-rw-rw-r--. 1 qemu  qemu     3.6M Apr 20 04:45 ramdisk

$ nova list
+--------------------------------------+------------+---------------+------------+-------------+--------------------+
| ID                                   | Name       | Status        | Task State | Power State | Networks           |
+--------------------------------------+------------+---------------+------------+-------------+--------------------+
| 16451180-3336-4f78-a04f-aa97c43139c6 | instance-1 | VERIFY_RESIZE | -          | Running     | private=10.0.0.111 |
| 75dc9c0b-b78e-475b-a039-f9b950fe83ed | instance-2 | ACTIVE        | -          | Running     | private=10.0.0.112 |
| 4f234773-11fe-4f88-95c9-39e90b0cff7d | instance-3 | ACTIVE        | -          | Running     | private=10.0.0.113 |
+--------------------------------------+------------+---------------+------------+-------------+--------------------+

$ nova resize-confirm instance-1               

$ nova list
+--------------------------------------+------------+--------+------------+-------------+--------------------+
| ID                                   | Name       | Status | Task State | Power State | Networks           |
+--------------------------------------+------------+--------+------------+-------------+--------------------+
| 16451180-3336-4f78-a04f-aa97c43139c6 | instance-1 | ACTIVE | -          | Running     | private=10.0.0.111 |
| 75dc9c0b-b78e-475b-a039-f9b950fe83ed | instance-2 | ACTIVE | -          | Running     | private=10.0.0.112 |
| 4f234773-11fe-4f88-95c9-39e90b0cff7d | instance-3 | ACTIVE | -          | Running     | private=10.0.0.113 |
+--------------------------------------+------------+--------+------------+-------------+--------------------+

$ ls -lah /opt/stack/data/nova/instances
total 36K
drwxr-xr-x. 8 diana root     4.0K Apr 21 03:59 .
drwxr-xr-x. 5 diana root     4.0K Apr 15 18:01 ..
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 21 03:29 16451180-3336-4f78-a04f-aa97c43139c6
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 04:49 4f234773-11fe-4f88-95c9-39e90b0cff7d
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 04:47 75dc9c0b-b78e-475b-a039-f9b950fe83ed
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 01:11 _base
-rw-rw-r--. 1 diana libvirtd   44 Apr 21 03:55 compute_nodes
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 01:11 locks
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 15 19:01 snapshots

$ ls -lah /opt/stack/data/nova/instances/16451180-3336-4f78-a04f-aa97c43139c6/
total 20M
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 21 03:29 .
drwxr-xr-x. 8 diana root     4.0K Apr 21 03:59 ..
-rw-rw----. 1 qemu  qemu      19K Apr 21 03:29 console.log
-rw-r--r--. 1 qemu  qemu      11M Apr 21 03:32 disk
-rw-rw-r--. 1 qemu  qemu     422K Apr 21 03:29 disk.config
-rw-r--r--. 1 diana libvirtd  347 Apr 21 03:29 disk.info
-rw-rw-r--. 1 qemu  qemu     4.8M Apr 21 03:29 kernel
-rw-rw-r--. 1 diana libvirtd 3.0K Apr 21 03:29 libvirt.xml
-rw-rw-r--. 1 qemu  qemu     3.6M Apr 21 03:29 ramdisk

$ ls -lah /opt/stack/data/nova/instances/_base/       
total 33M
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 20 01:11 .
drwxr-xr-x. 8 diana root     4.0K Apr 21 03:59 ..
-rw-rw-r--. 1 qemu  qemu      24M Apr 21 03:55 04faffa97ef02f0459451a02b56cbac0090cef27
-rw-rw-r--. 1 diana libvirtd 4.8M Apr 21 03:55 2a8b2549de39c18ef6f7c895272708afb26a8918
-rw-rw-r--. 1 diana libvirtd 3.6M Apr 21 03:55 eba9647fc092586c584b809eb350f030751d9460

$ cat /opt/stack/data/nova/instances/16451180-3336-4f78-a04f-aa97c43139c6/disk.info 
{
    "/opt/stack/data/nova/instances/16451180-3336-4f78-a04f-aa97c43139c6/disk": "qcow2",
    "/opt/stack/data/nova/instances/16451180-3336-4f78-a04f-aa97c43139c6/disk.config": "raw",
    "/opt/stack/data/nova/instances/16451180-3336-4f78-a04f-aa97c43139c6/kernel": "raw",
    "/opt/stack/data/nova/instances/16451180-3336-4f78-a04f-aa97c43139c6/ramdisk": "raw"
}

$ cat /opt/stack/data/nova/instances/16451180-3336-4f78-a04f-aa97c43139c6/libvirt.xml 
<domain type="qemu">
  <uuid>16451180-3336-4f78-a04f-aa97c43139c6</uuid>
  <name>instance-00000075</name>
  <memory>524288</memory>
  <vcpu>1</vcpu>
  <metadata>
    <nova:instance xmlns:nova="http://openstack.org/xmlns/libvirt/nova/1.0">
      <nova:package version="13.0.1"/>
      <nova:name>instance-1</nova:name>
      <nova:creationTime>2016-04-21 08:29:29</nova:creationTime>
      <nova:flavor name="m1.tiny">
        <nova:memory>512</nova:memory>
        <nova:disk>1</nova:disk>
        <nova:swap>0</nova:swap>
        <nova:ephemeral>0</nova:ephemeral>
        <nova:vcpus>1</nova:vcpus>
      </nova:flavor>
      <nova:owner>
        <nova:user uuid="d83e39dacfc549449c58987c3c99d379">admin</nova:user>
        <nova:project uuid="162df2e9319041029c8886f07911e9c7">admin</nova:project>
      </nova:owner>
      <nova:root type="image" uuid="ec3cbb5e-0ce8-4faa-96bd-cfa385122d9a"/>
    </nova:instance>
  </metadata>
  <sysinfo type="smbios">
    <system>
      <entry name="manufacturer">OpenStack Foundation</entry>
      <entry name="product">OpenStack Nova</entry>
      <entry name="version">13.0.1</entry>
      <entry name="serial">5cd17f94-687c-43ff-9ed2-733913575a4e</entry>
      <entry name="uuid">16451180-3336-4f78-a04f-aa97c43139c6</entry>
      <entry name="family">Virtual Machine</entry>
    </system>
  </sysinfo>
  <os>
    <type>hvm</type>
    <kernel>/opt/stack/data/nova/instances/16451180-3336-4f78-a04f-aa97c43139c6/kernel</kernel>
    <initrd>/opt/stack/data/nova/instances/16451180-3336-4f78-a04f-aa97c43139c6/ramdisk</initrd>
    <cmdline>root=/dev/vda console=tty0 console=ttyS0 no_timer_check</cmdline>
    <smbios mode="sysinfo"/>
  </os>
  <features>
    <acpi/>
    <apic/>
  </features>
  <cputune>
    <shares>1024</shares>
  </cputune>
  <clock offset="utc"/>
  <cpu match="exact">
    <topology sockets="1" cores="1" threads="1"/>
  </cpu>
  <devices>
    <disk type="file" device="disk">
      <driver name="qemu" type="qcow2" cache="none"/>
      <source file="/opt/stack/data/nova/instances/16451180-3336-4f78-a04f-aa97c43139c6/disk"/>
      <target bus="virtio" dev="vda"/>
    </disk>
    <disk type="file" device="cdrom">
      <driver name="qemu" type="raw" cache="none"/>
      <source file="/opt/stack/data/nova/instances/16451180-3336-4f78-a04f-aa97c43139c6/disk.config"/>
      <target bus="ide" dev="hdd"/>
    </disk>
    <interface type="bridge">
      <mac address="fa:16:3e:2c:48:e9"/>
      <model type="virtio"/>
      <driver name="qemu"/>
      <source bridge="br100"/>
      <filterref filter="nova-instance-instance-00000075-fa163e2c48e9"/>
    </interface>
    <serial type="file">
      <source path="/opt/stack/data/nova/instances/16451180-3336-4f78-a04f-aa97c43139c6/console.log"/>
    </serial>
    <serial type="pty"/>
    <graphics type="vnc" autoport="yes" keymap="en-us" listen="127.0.0.1"/>
    <video>
      <model type="cirrus"/>
    </video>
    <memballoon model="virtio">
      <stats period="10"/>
    </memballoon>
  </devices>
</domain>

```

* Now play with swap and ephemeral disks

```
$ nova flavor-show m1.micro
+----------------------------+--------------------------------------+
| Property                   | Value                                |
+----------------------------+--------------------------------------+
| OS-FLV-DISABLED:disabled   | False                                |
| OS-FLV-EXT-DATA:ephemeral  | 3                                    |
| disk                       | 2                                    |
| extra_specs                | {}                                   |
| id                         | a08ce472-c6bf-41bb-8a06-f0c7d54a3d36 |
| name                       | m1.micro                             |
| os-flavor-access:is_public | True                                 |
| ram                        | 128                                  |
| rxtx_factor                | 1.0                                  |
| swap                       | 4                                    |
| vcpus                      | 1                                    |
+----------------------------+--------------------------------------+

$ nova list
+--------------------------------------+------------+--------+------------+-------------+--------------------+
| ID                                   | Name       | Status | Task State | Power State | Networks           |
+--------------------------------------+------------+--------+------------+-------------+--------------------+
| 16451180-3336-4f78-a04f-aa97c43139c6 | instance-1 | ACTIVE | -          | Running     | private=10.0.0.111 |
| f8761e9b-515b-4415-b6da-7300056e4194 | instance-4 | ACTIVE | -          | Running     | private=10.0.0.114 |
+--------------------------------------+------------+--------+------------+-------------+--------------------+

$ nova show f8761e9b-515b-4415-b6da-7300056e4194
+--------------------------------------+----------------------------------------------------------------+
| Property                             | Value                                                          |
+--------------------------------------+----------------------------------------------------------------+
| OS-DCF:diskConfig                    | AUTO                                                           |
| OS-EXT-AZ:availability_zone          | nova                                                           |
| OS-EXT-SRV-ATTR:host                 | localhost.localdomain                                          |
| OS-EXT-SRV-ATTR:hostname             | instance-4                                                     |
| OS-EXT-SRV-ATTR:hypervisor_hostname  | localhost.localdomain                                          |
| OS-EXT-SRV-ATTR:instance_name        | instance-00000078                                              |
| OS-EXT-SRV-ATTR:kernel_id            | 08c625c9-e0d8-4197-bf13-e8ec3cbed615                           |
| OS-EXT-SRV-ATTR:launch_index         | 0                                                              |
| OS-EXT-SRV-ATTR:ramdisk_id           | 5e6b021a-2e7d-4193-a0c8-1c6fa298510d                           |
| OS-EXT-SRV-ATTR:reservation_id       | r-0zohcmt9                                                     |
| OS-EXT-SRV-ATTR:root_device_name     | /dev/vda                                                       |
| OS-EXT-SRV-ATTR:user_data            | -                                                              |
| OS-EXT-STS:power_state               | 1                                                              |
| OS-EXT-STS:task_state                | -                                                              |
| OS-EXT-STS:vm_state                  | active                                                         |
| OS-SRV-USG:launched_at               | 2016-04-21T10:48:28.000000                                     |
| OS-SRV-USG:terminated_at             | -                                                              |
| accessIPv4                           |                                                                |
| accessIPv6                           |                                                                |
| config_drive                         | True                                                           |
| created                              | 2016-04-21T10:48:16Z                                           |
| description                          | instance-4                                                     |
| flavor                               | m1.micro (a08ce472-c6bf-41bb-8a06-f0c7d54a3d36)                |
| hostId                               | 11f262edbfd66aeac438df805e1c53edfb32d0dc451c05eb767c9dbd       |
| host_status                          | UP                                                             |
| id                                   | f8761e9b-515b-4415-b6da-7300056e4194                           |
| image                                | cirros-0.3.4-x86_64-uec (ec3cbb5e-0ce8-4faa-96bd-cfa385122d9a) |
| key_name                             | -                                                              |
| locked                               | False                                                          |
| metadata                             | {}                                                             |
| name                                 | instance-4                                                     |
| os-extended-volumes:volumes_attached | []                                                             |
| private network                      | 10.0.0.114                                                     |
| progress                             | 0                                                              |
| security_groups                      | default                                                        |
| status                               | ACTIVE                                                         |
| tenant_id                            | 162df2e9319041029c8886f07911e9c7                               |
| updated                              | 2016-04-21T10:48:28Z                                           |
| user_id                              | d83e39dacfc549449c58987c3c99d379                               |
+--------------------------------------+----------------------------------------------------------------+

$ ls -lah /opt/stack/data/nova/instances/f8761e9b-515b-4415-b6da-7300056e4194/
total 20M
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 21 05:48 .
drwxr-xr-x. 7 diana root     4.0K Apr 21 05:48 ..
-rw-rw----. 1 qemu  qemu      20K Apr 21 05:48 console.log
-rw-r--r--. 1 qemu  qemu      11M Apr 21 05:49 disk
-rw-rw-r--. 1 qemu  qemu     422K Apr 21 05:48 disk.config
-rw-r--r--. 1 qemu  qemu     384K Apr 21 05:48 disk.eph0
-rw-r--r--. 1 diana libvirtd  527 Apr 21 05:48 disk.info
-rw-r--r--. 1 qemu  qemu     193K Apr 21 05:48 disk.swap
-rw-rw-r--. 1 qemu  qemu     4.8M Apr 21 05:48 kernel
-rw-rw-r--. 1 diana libvirtd 3.5K Apr 21 05:48 libvirt.xml
-rw-rw-r--. 1 qemu  qemu     3.6M Apr 21 05:48 ramdisk

$ ls -lah /opt/stack/data/nova/instances/_base/       
total 98M
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 21 05:48 .
drwxr-xr-x. 7 diana root     4.0K Apr 21 05:48 ..
-rw-rw-r--. 1 qemu  qemu      24M Apr 21 05:48 04faffa97ef02f0459451a02b56cbac0090cef27
-rw-rw-r--. 1 diana libvirtd 4.8M Apr 21 05:48 2a8b2549de39c18ef6f7c895272708afb26a8918
-rw-rw-r--. 1 diana libvirtd 3.6M Apr 21 05:48 eba9647fc092586c584b809eb350f030751d9460
-rw-r--r--. 1 qemu  qemu     3.0G Apr 21 05:48 ephemeral_3_40d1d2c
-rw-r--r--. 1 qemu  qemu     4.0M Apr 21 05:48 swap_4

$ ls -lah /opt/stack/data/nova/instances/      
total 32K
drwxr-xr-x. 7 diana root     4.0K Apr 21 05:48 .
drwxr-xr-x. 5 diana root     4.0K Apr 15 18:01 ..
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 21 03:29 16451180-3336-4f78-a04f-aa97c43139c6
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 21 05:48 _base
-rw-rw-r--. 1 diana libvirtd   43 Apr 21 05:16 compute_nodes
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 21 05:48 f8761e9b-515b-4415-b6da-7300056e4194
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 21 05:48 locks
drwxrwxr-x. 2 diana libvirtd 4.0K Apr 15 19:01 snapshots

$ cat /opt/stack/data/nova/instances/f8761e9b-515b-4415-b6da-7300056e4194/disk.info | python -m json.tool 
{
    "/opt/stack/data/nova/instances/f8761e9b-515b-4415-b6da-7300056e4194/disk": "qcow2",
    "/opt/stack/data/nova/instances/f8761e9b-515b-4415-b6da-7300056e4194/disk.config": "raw",
    "/opt/stack/data/nova/instances/f8761e9b-515b-4415-b6da-7300056e4194/disk.eph0": "qcow2",
    "/opt/stack/data/nova/instances/f8761e9b-515b-4415-b6da-7300056e4194/disk.swap": "qcow2",
    "/opt/stack/data/nova/instances/f8761e9b-515b-4415-b6da-7300056e4194/kernel": "raw",
    "/opt/stack/data/nova/instances/f8761e9b-515b-4415-b6da-7300056e4194/ramdisk": "raw"
}

$ ssh cirros@10.0.0.114

$ df -h
Filesystem                Size      Used Available Use% Mounted on
/dev                     53.2M         0     53.2M   0% /dev
/dev/vda                 23.2M      9.6M     12.4M  44% /
tmpfs                    56.8M         0     56.8M   0% /dev/shm
tmpfs                   200.0K    108.0K     92.0K  54% /run
/dev/vdb                  3.0G     68.5M      2.7G   2% /mnt
```