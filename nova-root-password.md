- Context: Red Hat Bug #1322407 - [nova reset-password command not able to reset password of instance having selinux in enforcing mode](https://bugzilla.redhat.com/show_bug.cgi?id=1322407)
- [RHEL 7.2] Policy for command setting root/administrator account password, https://bugzilla.redhat.com/show_bug.cgi?id=1243458
- [Fedora 22] Policy for command setting root/administrator account password, https://bugzilla.redhat.com/show_bug.cgi?id=1243459
- RFE: provide API for setting root/administrator account password via QEMU guest agent, https://bugzilla.redhat.com/show_bug.cgi?id=1174177
- Report an unclear error while set password for a non-exsitent user inside the guest, https://bugzilla.redhat.com/show_bug.cgi?id=1247822
- What version of the selinux-policy RPM do they have? For example, I have:
```
$ sudo rpm -qa | grep selinux-policy
selinux-policy-targeted-3.13.1-122.fc22.noarch
selinux-policy-3.13.1-122.fc22.noarch
```