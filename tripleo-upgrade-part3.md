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

```
(undercloud) [stack@undercloud ~]$ ls -la /etc/yum.repos.d/delorean*
-rw-r--r--. 1 root root 225 Mar 27 16:54 /etc/yum.repos.d/delorean-current.repo
-rw-r--r--. 1 root root 446 Mar 27 16:37 /etc/yum.repos.d/delorean-deps-ocata.repo
-rw-r--r--. 1 root root 441 Mar 27 16:42 /etc/yum.repos.d/delorean-deps.repo
-rw-r--r--. 1 root root 237 Mar 27 17:12 /etc/yum.repos.d/delorean-ocata.repo
-rw-r--r--. 1 root root 219 Mar 27 16:39 /etc/yum.repos.d/delorean.repo
```

```
(undercloud) [stack@undercloud ~]$ sudo rm /etc/yum.repos.d/delorean*
(undercloud) [stack@undercloud ~]$ sudo mv /home/stack/REPOBACKUP/* /etc/yum.repos.d/
```