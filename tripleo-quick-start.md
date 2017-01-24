* https://github.com/openstack/tripleo-quickstart
* [host] Create a new VM
* [guest] Make sure sshd is running
   - `systemctl start sshd.service`
   - `systemctl enable sshd.service`
* [host] Generate ssh keys & copy them to the guest
   - `ssh-keygen`
   - `ssh-copy-id root@192.168.122.154`
* [host] Declare `$VIRTHOST` and test it
   - `VIRTHOST=192.168.122.154`
   - `ssh root@$VIRTHOST uname -a`
* [host] Grab the quickstart script & install dependencies
  - `wget https://raw.githubusercontent.com/openstack/tripleo-quickstart/master/quickstart.sh`
  - `bash quickstart.sh --install-deps`
* [host] Deploy tripleo
  - `bash quickstart.sh $VIRTHOST`
* Deploy failed:
  - http://paste.openstack.org/show/596289/

    ```
TASK [setup] *******************************************************************
Tuesday 24 January 2017  13:03:34 -0500 (0:00:00.359)       0:00:01.825 ******* 
fatal: [192.168.122.154]: FAILED! => {"changed": false, "failed": true, "module_stderr": "Connection to 192.168.122.154 closed.\r\n", "module_stdout": "/bin/sh: /usr/bin/python: No such file or directory\r\n", "msg": "MODULE FAILURE"}
    ```
* [guest] Install python 2 (system python is 3 on fedora 24)
 - `dnf -y install python2-dnf`
* [host] Try again
  - `bash quickstart.sh $VIRTHOST`

