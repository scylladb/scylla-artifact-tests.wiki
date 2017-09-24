### Get ISO

axel http://mirrors.kernel.org/oracle/OL7/u4/x86_64/OracleLinux-R7-U4-Server-x86_64-dvd.iso

### install oel7.4 vm

```
1. create disks for vm
# sudo qemu-img create -f qcow2 /home/images/oel74.qcow2 20G
# sudo qemu-img create -f qcow2 /home/images/oel74.disk2.qcow2 15G

2. manually install
# virt-install \
        --name oel7.4 \
        --ram 4096 \
        --disk path=/home/images/oel74.qcow2,size=8 \
        --vcpus 1 \
        --os-type linux \
        --os-variant generic \
        --network bridge=virbr0 \
        --graphics none \
        --console pty,target_type=serial \
        --location '/home/images/OracleLinux-R7-U4-Server-x86_64-dvd.iso' \
        --extra-args 'console=ttyS0,115200n8 serial'



```