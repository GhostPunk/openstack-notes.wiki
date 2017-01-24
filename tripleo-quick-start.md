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
* [host] Deploy failed:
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
* [host] Deploy failed:
  - http://paste.openstack.org/show/596292/

    ```
TASK [provision/remote : Configure non-root user authorized_keys] **************
task path: /home/diana/.quickstart/tripleo-quickstart/roles/provision/remote/tasks/main.yml:54
Tuesday 24 January 2017  13:13:46 -0500 (0:00:00.251)       0:01:15.937 ******* 
failed: [192.168.122.154] (item=ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDkQU/w3F7VndwyLOT99XeJ1Y2bcf6NVUCAUc+zXUvoBkJfU5o5Cwbr8u+nmVL5AgkIWRUjmu0UQXU/qRUey6Efe8JklAgT3Vw97qzErgGl8EoX+JY9zPDb1ySx2/DK9rt2C1rTZUc2rFsbJznuVIQlsPz4lk9tAXAo/lisp1MnWM7p+uhJNZ8hSQ7ByVjHgz+c4HOJBqBjWmayMix3xwcnAqj0AN+RaYd/eXJhPbo9YH8pBBDGFgbWhCe3aLX10F4twj2MXpH2r5AhC6SJCZmy18mYMsarW6++bnRNuTUsvEU98g/T2qlTfqG5esDYesNYXIX6Lle0+CP7MGNv46BOjRAqERnkM2ndZ3u1PjeQ4ZsCbOqvcb9TVBlfEgwUO2oeT8gc8raIJTc8nHsz9alTQwjZ6jC0vC1wgbltWliDET5Nr6fz/dvldPDxFlHjq/89gPx5I0/dngtV8C6GeiBEzawu8bpkpHex+WA1i9Vdn4R2WTkLob9MKB9xtpOPa+JBoxkh0ILvwvv417CVx+7/ZoC2TGiyC9KSNdhM8jEN/CCwIrgDTV+dkVeTJcw8aTEmmjVeRl/A5o+GfXWf71L3AGqL53RizvO+aIsUrvPORcYPvk1ZKsNh7q3I6m2MiIjk66PD6P7mTWnX0945jZx+5jVZATzLoVrr++LWOkiM5Q== ansible_generated_virt_host) => {"failed": true, "item": "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDkQU/w3F7VndwyLOT99XeJ1Y2bcf6NVUCAUc+zXUvoBkJfU5o5Cwbr8u+nmVL5AgkIWRUjmu0UQXU/qRUey6Efe8JklAgT3Vw97qzErgGl8EoX+JY9zPDb1ySx2/DK9rt2C1rTZUc2rFsbJznuVIQlsPz4lk9tAXAo/lisp1MnWM7p+uhJNZ8hSQ7ByVjHgz+c4HOJBqBjWmayMix3xwcnAqj0AN+RaYd/eXJhPbo9YH8pBBDGFgbWhCe3aLX10F4twj2MXpH2r5AhC6SJCZmy18mYMsarW6++bnRNuTUsvEU98g/T2qlTfqG5esDYesNYXIX6Lle0+CP7MGNv46BOjRAqERnkM2ndZ3u1PjeQ4ZsCbOqvcb9TVBlfEgwUO2oeT8gc8raIJTc8nHsz9alTQwjZ6jC0vC1wgbltWliDET5Nr6fz/dvldPDxFlHjq/89gPx5I0/dngtV8C6GeiBEzawu8bpkpHex+WA1i9Vdn4R2WTkLob9MKB9xtpOPa+JBoxkh0ILvwvv417CVx+7/ZoC2TGiyC9KSNdhM8jEN/CCwIrgDTV+dkVeTJcw8aTEmmjVeRl/A5o+GfXWf71L3AGqL53RizvO+aIsUrvPORcYPvk1ZKsNh7q3I6m2MiIjk66PD6P7mTWnX0945jZx+5jVZATzLoVrr++LWOkiM5Q== ansible_generated_virt_host", "msg": "Aborting, target uses selinux but python bindings (libselinux-python) aren't installed!"}
    ```
* [guest] Install missing dependency
  - `dnf install libselinux-python` 
* [host] Try again
  - `bash quickstart.sh $VIRTHOST`
* [host] Deploy failed:
  - http://paste.openstack.org/show/596293/

    ```
TASK [provision/support_check : Check the linux distro] ************************
task path: /home/diana/.quickstart/tripleo-quickstart/roles/provision/support_check/tasks/main.yml:3
Tuesday 24 January 2017  13:20:42 -0500 (0:00:02.960)       0:01:15.073 ******* 
fatal: [192.168.122.154]: FAILED! => {
    "changed": false, 
    "failed": true, 
    "failed_when_result": true, 
    "msg": "Unfortunately your linux distribution is not supported at the moment. We welcome community support, please see https://github.com/openstack/tripleo-quickstart .\nTo run quickstart with out this check set 'quickstart.sh -e supported_distro_check=false'"
}
    ```
* [host] Be bold :)
  - `bash quickstart.sh -e supported_distro_check=false $VIRTHOST`
* [host] Deploy failed
  - http://paste.openstack.org/show/596295/

    ```
    ```
