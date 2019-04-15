## machine & jenkins job

The vm is installed on `@Huginn`, an Jenkins jobs (artifact-tests) need to be added (as scylla-2.0-centos-rpm-test, scylla-2.0-debian8-deb-test)

#### Install debian9 vm

1. create disks for vm

```
# sudo qemu-img create -f qcow2 /var/lib/libvirt/images/debian9.qcow2 20G
# sudo qemu-img create -f qcow2 /var/lib/libvirt/images/debian9.disk2.qcow2 15G
```

2. manually network install

```
# virt-install \
        --name debian9 \
        --ram 4096 \
        --disk path=/var/lib/libvirt/images/debian9.qcow2,size=8 \
        --vcpus 1 \
        --os-type linux \
        --os-variant generic \
        --network bridge=virbr0 \
        --graphics none \
        --console pty,target_type=serial \
        --location 'http://ftp.nl.debian.org/debian/dists/stretch/main/installer-amd64/' \
        --extra-args 'console=ttyS0,115200n8 serial'
details:
- choose Israel timezone (same as Huginn)
- choose `mirror.isoc.org.il` archive mirror

```

### debian9 vm setup:

1. 
1.1 comment `PermitRootLogin` in /etc/ssh/sshd_config, otherwise root can't login

```
#PermitRootLogin without-password
PermitRootLogin yes
```

1.2 disable apt-dail timer

```
root@debian9:~# systemctl disable apt-daily-upgrade.timer
Removed /etc/systemd/system/timers.target.wants/apt-daily-upgrade.timer.
root@debian9:~# systemctl disable apt-daily.timer
Removed /etc/systemd/system/timers.target.wants/apt-daily.timer.
```

2. install basic package

```
apt-get install sudo vim gcc git w3m curl
apt-get install python-pip pkg-config libvirt-dev libxml-dev python-dev libffi-dev
apt-get install python-mysqldb 
apt-get install software-properties-common  
apt-get install openjdk-8-jre-headless
```

3. apt-get upgrade

4. install avocado requestments

```
pip install -r https://raw.githubusercontent.com/avocado-framework/avocado/36lts/requirements.txt
``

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

Existing xml of root disk:
```
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2'/>
      <source file='/var/lib/libvirt/images/debian9.qcow2'/>
      <target dev='hda' bus='ide'/>
      <address type='drive' controller='0' bus='0' target='0' unit='0'/>
    </disk>
```

Add following config for second disk:
```
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2'/>
      <source file='/var/lib/libvirt/images/debian9.disk2.qcow2'/>
      <target dev='hdb' bus='ide'/>
      <address type='drive' controller='0' bus='0' target='0' unit='1'/>
    </disk>
```

8. create snapshot, Jenkins job will recover vm to the clean point at the beginning of real tests.

```
virsh snapshot-create-as --domain debian9 --name debian9-orig
```

### Add new Jenkins jobs for debian9

```
copy job/scylla-t-debian8-deb-test -> job/scylla-t-debian9-deb-test
copy job/scylla-2.0-debian8-deb-test -> job/scylla-2.0-debian9-deb-test

update the trigger configs
```