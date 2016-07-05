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

* Links
 - http://www.rushiagr.com/blog/2013/03/20/openstack-tempest-quick-start-with-devstack/
 - http://blog.coolsvap.net/2014/04/28/writing-my-first-openstack-tempest-test-case/
 - http://www.tech-thoughts-blog.com/2013/08/licstart-following-is-entire-license.html?m=1
 - https://dague.net//presentations/tempest-101/#/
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

* Hmmm.... actually, tempest appears to be installed with devstack.
  - Now on a fresh VM with devstack: [full logs](http://paste.openstack.org/show/525999/)
```
$ cd /opt/stack/tempest/

$ ls
data         README.rst        run_tests.sh      tempest.log
doc          releasenotes      setup.cfg         test-requirements.txt
etc          requirements.txt  setup.py          tools
HACKING.rst  REVIEWING.rst     tempest           tox.ini
LICENSE      run_tempest.sh    tempest.egg-info

$ tox -e smoke

...

Ran: 80 tests in 512.0000 sec.
 - Passed: 44
 - Skipped: 36
 - Expected Fail: 0
 - Unexpected Success: 0
 - Failed: 0
Sum of execute time for each test: 683.3501 sec.
```


* Tips from IRC:
  * mriedem said to check out the `test_volume_boot_pattern` test for examples of sshing to the guest to verify something. FYI - That test takes about 7 minutes to run.
  * He also said to check out the `test_resize_volume_backed_server_confirm` test scenerio in `test_server_advanced_ops`:

```
$ time testr run tempest.scenario.test_volume_boot_pattern
running=OS_STDOUT_CAPTURE=${OS_STDOUT_CAPTURE:-1} \
OS_STDERR_CAPTURE=${OS_STDERR_CAPTURE:-1} \
OS_TEST_TIMEOUT=${OS_TEST_TIMEOUT:-500} \
${PYTHON:-python} -m subunit.run discover -t /home/diana/envs/tempest/lib/python2.7/site-packages/tempest /home/diana/envs/tempest/lib/python2.7/site-packages/tempest/test_discover --list 
running=OS_STDOUT_CAPTURE=${OS_STDOUT_CAPTURE:-1} \
OS_STDERR_CAPTURE=${OS_STDERR_CAPTURE:-1} \
OS_TEST_TIMEOUT=${OS_TEST_TIMEOUT:-500} \
${PYTHON:-python} -m subunit.run discover -t /home/diana/envs/tempest/lib/python2.7/site-packages/tempest /home/diana/envs/tempest/lib/python2.7/site-packages/tempest/test_discover  --load-list /tmp/tmputRcIx
Ran 4 (+4) tests in 436.963s
PASSED (id=6)

real	7m19.963s
user	0m5.034s
sys	0m0.596s
```

```
$ time testr run tempest.scenario.test_server_advanced_ops                                         
running=OS_STDOUT_CAPTURE=${OS_STDOUT_CAPTURE:-1} \
OS_STDERR_CAPTURE=${OS_STDERR_CAPTURE:-1} \
OS_TEST_TIMEOUT=${OS_TEST_TIMEOUT:-500} \
${PYTHON:-python} -m subunit.run discover -t /home/diana/envs/tempest/lib/python2.7/site-packages/tempest /home/diana/envs/tempest/lib/python2.7/site-packages/tempest/test_discover --list 
running=OS_STDOUT_CAPTURE=${OS_STDOUT_CAPTURE:-1} \
OS_STDERR_CAPTURE=${OS_STDERR_CAPTURE:-1} \
OS_TEST_TIMEOUT=${OS_TEST_TIMEOUT:-500} \
${PYTHON:-python} -m subunit.run discover -t /home/diana/envs/tempest/lib/python2.7/site-packages/tempest /home/diana/envs/tempest/lib/python2.7/site-packages/tempest/test_discover  --load-list /tmp/tmpcLn88K
Ran 2 (+2) tests in 92.156s
PASSED (id=8)

real	1m35.014s
user	0m2.870s
sys	0m0.365s
```

- The tempest config defines two flavors you can use during a test. Those flavors against devstack are:
```
flavor_ref_alt = 84
flavor_ref = 42

$ nova flavor-show 42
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

$ nova flavor-show 84
+----------------------------+----------+
| Property                   | Value    |
+----------------------------+----------+
| OS-FLV-DISABLED:disabled   | False    |
| OS-FLV-EXT-DATA:ephemeral  | 0        |
| disk                       | 0        |
| extra_specs                | {}       |
| id                         | 84       |
| name                       | m1.micro |
| os-flavor-access:is_public | True     |
| ram                        | 128      |
| rxtx_factor                | 1.0      |
| swap                       |          |
| vcpus                      | 1        |
+----------------------------+----------+
```
* Neither of these flavors use swap or ephemeral disks. Can I create new flavors in tempest tests?

* What about this test? Anything useful here?
  - https://github.com/openstack/tempest/blob/dcc559792320d6cd087f658a3c49a88104493dc5/tempest/scenario/test_baremetal_basic_ops.py#L98
```
    def test_baremetal_server_ops(self):
        ...

        # We expect the ephemeral partition to be mounted on /mnt and to have
        # the same size as our flavor definition.
        eph_size = self.get_flavor_ephemeral_size()
        if eph_size:
            self.verify_partition(vm_client, 'ephemeral0', '/mnt', eph_size)
```
 - `verify_partition`: https://github.com/openstack/tempest/blob/dcc559792320d6cd087f658a3c49a88104493dc5/tempest/scenario/test_baremetal_basic_ops.py#L43
```
$ ssh cirros@10.0.0.2 
cirros@10.0.0.2's password: 
$ blkid
/dev/vda: LABEL="cirros-rootfs" UUID="d42bb4a4-04bb-49b0-8821-5b813116b17b" SEC_TYPE="ext2" TYPE="ext3" 
/dev/vdb: LABEL="ephemeral0" UUID="0bdcb911-a286-4bf4-af16-83c3b34a440a" TYPE="ext4" 
/dev/sr0: LABEL="config-2" TYPE="iso9660" 
/dev/vdc: UUID="b21cb6c1-13d9-4f71-b3d0-31ecf573fa5b" TYPE="swap" 
```
