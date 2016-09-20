### Before:

### After:

```
[diana@localhost devstack]$ grep preallocate /etc/nova/nova.conf 
preallocate_images = space

[diana@localhost devstack]$ grep native /opt/stack/data/nova/instances/1a3c4a79-7094-49c1-b30f-e3e57b55b8b6/libvirt.xml
      <driver name="qemu" type="qcow2" cache="none" io="native"/>
      <driver name="qemu" type="raw" cache="none" io="native"/>
```

- Full libvirt.xml

```
$ cat /opt/stack/data/nova/instances/1a3c4a79-7094-49c1-b30f-e3e57b55b8b6/libvirt.xml 
<domain type="qemu">
  <uuid>1a3c4a79-7094-49c1-b30f-e3e57b55b8b6</uuid>
  <name>instance-00000001</name>
  <memory>65536</memory>
  <vcpu>1</vcpu>
  <metadata>
    <nova:instance xmlns:nova="http://openstack.org/xmlns/libvirt/nova/1.0">
      <nova:package version="13.0.1"/>
      <nova:name>instance-1</nova:name>
      <nova:creationTime>2016-04-15 21:17:32</nova:creationTime>
      <nova:flavor name="m1.nano">
        <nova:memory>64</nova:memory>
        <nova:disk>0</nova:disk>
        <nova:swap>0</nova:swap>
        <nova:ephemeral>0</nova:ephemeral>
        <nova:vcpus>1</nova:vcpus>
      </nova:flavor>
      <nova:owner>
        <nova:user uuid="d83e39dacfc549449c58987c3c99d379">admin</nova:user>
        <nova:project uuid="162df2e9319041029c8886f07911e9c7">admin</nova:project>
      </nova:owner>
      <nova:root type="image" uuid="ec3cbb5e-0ce8-4faa-96bd-cfa385122d9a"/>
    </nova:instance>
  </metadata>
  <sysinfo type="smbios">
    <system>
      <entry name="manufacturer">OpenStack Foundation</entry>
      <entry name="product">OpenStack Nova</entry>
      <entry name="version">13.0.1</entry>
      <entry name="serial">5cd17f94-687c-43ff-9ed2-733913575a4e</entry>
      <entry name="uuid">1a3c4a79-7094-49c1-b30f-e3e57b55b8b6</entry>
      <entry name="family">Virtual Machine</entry>
    </system>
  </sysinfo>
  <os>
    <type>hvm</type>
    <kernel>/opt/stack/data/nova/instances/1a3c4a79-7094-49c1-b30f-e3e57b55b8b6/kernel</kernel>
    <initrd>/opt/stack/data/nova/instances/1a3c4a79-7094-49c1-b30f-e3e57b55b8b6/ramdisk</initrd>
    <cmdline>root=/dev/vda console=tty0 console=ttyS0 no_timer_check</cmdline>
    <smbios mode="sysinfo"/>
  </os>
  <features>
    <acpi/>
    <apic/>
  </features>
  <cputune>
    <shares>1024</shares>
  </cputune>
  <clock offset="utc"/>
  <cpu match="exact">
    <topology sockets="1" cores="1" threads="1"/>
  </cpu>
  <devices>
    <disk type="file" device="disk">
      <driver name="qemu" type="qcow2" cache="none" io="native"/>
      <source file="/opt/stack/data/nova/instances/1a3c4a79-7094-49c1-b30f-e3e57b55b8b6/disk"/>
      <target bus="virtio" dev="vda"/>
    </disk>
    <disk type="file" device="cdrom">
      <driver name="qemu" type="raw" cache="none" io="native"/>
      <source file="/opt/stack/data/nova/instances/1a3c4a79-7094-49c1-b30f-e3e57b55b8b6/disk.config"/>
      <target bus="ide" dev="hdd"/>
    </disk>
    <interface type="bridge">
      <mac address="fa:16:3e:fd:09:5a"/>
      <model type="virtio"/>
      <driver name="qemu"/>
      <source bridge="br100"/>
      <filterref filter="nova-instance-instance-00000001-fa163efd095a"/>
    </interface>
    <serial type="file">
      <source path="/opt/stack/data/nova/instances/1a3c4a79-7094-49c1-b30f-e3e57b55b8b6/console.log"/>
    </serial>
    <serial type="pty"/>
    <graphics type="vnc" autoport="yes" keymap="en-us" listen="127.0.0.1"/>
    <video>
      <model type="cirrus"/>
    </video>
    <memballoon model="virtio">
      <stats period="10"/>
    </memballoon>
  </devices>
</domain>
```