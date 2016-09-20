BEFPRE:

AFTER:

```
[diana@localhost devstack]$ grep preallocate /etc/nova/nova.conf 
preallocate_images = space

[diana@localhost devstack]$ grep native /opt/stack/data/nova/instances/1a3c4a79-7094-49c1-b30f-e3e57b55b8b6/libvirt.xml
      <driver name="qemu" type="qcow2" cache="none" io="native"/>
      <driver name="qemu" type="raw" cache="none" io="native"/>
```