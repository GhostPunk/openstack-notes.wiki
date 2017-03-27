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
* Get and enable new repos for NEW_VERSION:
```
[stack@undercloud ~]$ sudo curl -L -o /etc/yum.repos.d/delorean-ocata.repo https://trunk.rdoproject.org/centos7-oacata/current/delorean.repo
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   234  100   234    0     0    333      0 --:--:-- --:--:-- --:--:--   334
[stack@undercloud ~]$ sudo curl -L -o /etc/yum.repos.d/delorean-deps-ocata.repo https://trunk.rdoproject.org/centos7-ocata/delorean-deps.repo
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   446  100   446    0     0   1174      0 --:--:-- --:--:-- --:--:--  1186
```

