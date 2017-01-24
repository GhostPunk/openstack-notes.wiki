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

