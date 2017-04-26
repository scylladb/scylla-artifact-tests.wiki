## Virtual machine created by Libvirt

#### Description

The Virtual machines should be prepared firstly, Avocado will directly use them.

#### cmdline example

```
sudo avocado --show all run scylla-artifacts.py --vm-domain centos7 --vm-cleanup --vm-username root --vm-hostname 192.168.122.xx --vm-password xxxxxx --xunit "$WORKSPACE/results.xml" --job-results-dir "$WORKSPACE" --multiplex scylla-artifacts.yaml

Virual machine related parameters:
--vm-domain centos7
--vm-cleanup
--vm-username root
--vm-hostname 192.168.122.xx
--vm-password 
```

#### Added second disk to virtual machine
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

#### Description

AMI Instances will be created when test starts, Avocado uses [avocado-ec2 project](https://github.com/avocado-framework/avocado-ec2)

AWS auth should be prepared.

```
$ ls ~/.aws
config          credentials
```

