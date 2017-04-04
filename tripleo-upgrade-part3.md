```
[diana@localhost ~]$ ssh -F $HOME/.quickstart/ssh.config.ansible undercloud
[stack@undercloud ~]$ export CURRENT_VERSION=newton
[stack@undercloud ~]$ export NEW_VERSION=ocata
```

```
(undercloud) [stack@undercloud ~]$ ls -la /home/stack/REPOBACKUP/
total 12
drwxrwxr-x. 2 stack stack   53 Mar 27 16:34 .
drwx------. 8 stack stack 4096 Mar 27 16:33 ..
-rw-r--r--. 1 root  root   449 Feb 28 22:10 delorean-deps.repo
-rw-r--r--. 1 root  root   233 Feb 28 22:10 delorean.repo
```