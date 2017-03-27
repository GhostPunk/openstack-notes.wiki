* https://docs.openstack.org/developer/tripleo-docs/post_deployment/upgrade.html
* Disable the old OpenStack release repositories and enable new release repositories on the undercloud:
```
[diana@localhost ~]$ ssh -F $HOME/.quickstart/ssh.config.ansible undercloud
[stack@undercloud ~]$ export CURRENT_VERSION=newton
[stack@undercloud ~]$ export NEW_VERSION=ocata
```
* Backup and disable current repos. Note that the repository files might be named differently depending on your installation:
```
[stack@undercloud ~]$ mkdir /home/stack/REPOBACKUP
[stack@undercloud ~]$ ls /etc/yum.repos.d/delorean*
/etc/yum.repos.d/delorean-deps.repo  /etc/yum.repos.d/delorean.repo
[stack@undercloud ~]$ sudo mv /etc/yum.repos.d/delorean* /home/stack/REPOBACKUP/
```

