machine & jenkins job
=================
The vm is installed in huginn, and I will add a jenkins job later (as centos-7.3)

install_debian.sh
=============
```
# sudo qemu-img create -f qcow2 /var/lib/libvirt/images/debian8.qcow2 20G
# sudo qemu-img create -f qcow2 /var/lib/libvirt/images/debian8.disk2.qcow2 15G
# virt-install \
        --name debian8 \
        --ram 4096 \
        --disk path=/var/lib/libvirt/images/debian8.qcow2,size=8 \
        --vcpus 1 \
        --os-type linux \
        --os-variant generic \
        --network bridge=virbr0 \
        --graphics none \
        --console pty,target_type=serial \
        --location 'http://ftp.nl.debian.org/debian/dists/jessie/main/installer-amd64/' \
        --extra-args 'console=ttyS0,115200n8 serial'
```
Set root partition to ``XFS`` format

debian8 vm setup:
==============
1. comment `PermitRootLogin` in /etc/ssh/sshd_config, otherwise root can't login
`#PermitRootLogin without-password`
PermitRootLogin yes

2. apt-get upgrade

3. 5. install basic package (ifconfig)
```
apt-get install python-pip vim gcc git pkg-config libvirt-dev libxml-dev w3m
apt-get install software-properties-common sudo curl
apt-get install openjdk-8-jre-headless
```

4. install avocado requestments

`pip install -r https://raw.githubusercontent.com/avocado-framework/avocado/36lts/requirements.txt`

5. install avocado
```
apt-get install python-pip
pip install avocado-framework==36.4
```

6. update timezone (Israel)
```
root@debian:/etc# cat /etc/timezone 
Asia/Jerusalem
```

7. setup second disk

```
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2'/>
      <source file='/var/lib/libvirt/images/debian8.qcow2'/>
      <target dev='hda' bus='ide'/>
      <address type='drive' controller='0' bus='0' target='0' unit='0'/>
    </disk>
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2'/>
      <source file='/var/lib/libvirt/images/debian8.disk2.qcow2'/>
      <target dev='hdb' bus='ide'/>
      <address type='drive' controller='0' bus='0' target='0' unit='1'/>
    </disk>
```

8. create snapshot

`virsh snapshot-create-as --domain debian8 --name debian8-orig`


copy job/scylla-t-debian8-deb-test -> job/scylla-t-debian9-deb-test
copy job/scylla-2.0-debian8-deb-test -> job/scylla-2.0-debian9-deb-test
