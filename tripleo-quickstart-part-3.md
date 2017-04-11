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