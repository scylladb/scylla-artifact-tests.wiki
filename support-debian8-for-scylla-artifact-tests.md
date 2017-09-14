machine & jenkins job
=================
The vm is installed in huginn, and I will add a jenkins job later (as centos-7.3)

install_debian.sh
=============
```
# sudo qemu-img create -f qcow2 /var/lib/libvirt/images/debian8.qcow2 20G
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

2. 5. install basic package (ifconfig)
`apt-get install python-pip vim gcc git pkg-config libvirt-dev libxml-dev`

2. install avocado requestments

`pip install -r https://raw.githubusercontent.com/avocado-framework/avocado/36lts/requirements.txt`

3. install avocado
```
apt-get install python-pip
pip install avocado-framework==36.4
```

4. update timezone (Israel)
root@debian:/etc# cat /etc/timezone 
Asia/Jerusalem

