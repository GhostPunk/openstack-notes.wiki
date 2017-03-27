* https://docs.openstack.org/developer/tripleo-docs/post_deployment/upgrade.html
* Disable the old OpenStack release repositories and enable new release repositories on the undercloud:
```
[diana@localhost ~]$ ssh -F $HOME/.quickstart/ssh.config.ansible undercloud
[stack@undercloud ~]$ export CURRENT_VERSION=newton
[stack@undercloud ~]$ export NEW_VERSION=ocata
```

