## Virtual machine created by Libvirt

#### added second disk to virtual machine
[RHEL, virtual guide: 21.26. ADDING MULTIFUNCTION PCI DEVICES TO KVM GUEST VIRTUAL MACHINES](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Virtualization_Deployment_and_Administration_Guide/sect-Editing_a_guest_virtual_machines_configuration_file-Adding_multifunction_PCI_devices_to_KVM_guest_virtual_machines.html)

```
1. create a disk file (qcow2 format, same as first disk)

# cd /var/lib/libvirt/images/
# sudo qemu-img create -f qcow2 ubuntu16.04.disk2.qcow2 15G

2. revert domain to snapshot backup, and start it

# /jenkins/scylla-artifact-tests/libvirt-check.sh ubuntu16

3. edit the domain xml (add new disk)

# sudo edit ubuntu16

    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2'/>
      <source file='/var/lib/libvirt/images/ubuntu16.04.disk2.qcow2'/>
      <target dev='vdb' bus='virtio'/>
    </disk>

4. restart vm check the second disk is identified

# fdisk -l

5. shutdown vm, recreate the internal snapshot
```

## AMI instance

#### Instance is created by [avocado-ec2](https://github.com/avocado-framework/avocado-ec2)

AWS auth should be prepared.

```
$ ls ~/.aws
config          credentials
```

