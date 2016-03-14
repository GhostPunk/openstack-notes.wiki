* https://bugzilla.redhat.com/show_bug.cgi?id=1313254
* https://github.com/openstack/nova/blob/master/nova/image/glance.py
* Easier to read traces from the Red Hat bug report: http://paste.openstack.org/show/490396/
* This is returning a generator, so it will never raise an exception causing it to retry:
  * https://github.com/openstack/nova/blob/83261f3106a8bdde38d258a74da777add4956290/nova/image/glance.py#L249