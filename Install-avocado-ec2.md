```
# clean old avocado files
sudo pip uninstall avocado-framework
sudo rm -rfi /usr/lib/python2.7/site-packages/avocado*

# install avocado 36.4
sudo yum install epel-release -y; sudo yum install -y gcc openssl-devel python-devel python2-pip libvirt libvirt-devel pkgconfig gdb-gdbserver git && sudo pip install -r https://raw.githubusercontent.com/avocado-framework/avocado/36lts/requirements.txt && sudo pip install avocado-framework==36.4

# downgrade fabric
sudo pip install fabric==1.11.3

# install avocado-ec2
git clone https://github.com/amoskong/avocado-ec2
cd avocado-ec2
sudo pip install -r requirements.txt
git checkout -b branch-scylladb origin/branch-scylladb
sudo make install

# test
avocado run /bin/true
avocado --version
avocado plugins

# Execute AMI-test:

avocado run scylla-artifacts.py --ec2-ami-id ami-0f620a0d5de7ea28a --ec2-ami-distro-type el --ec2-login-timeout 500 --ec2-ami-username centos --ec2-security-group-ids sg-01e9d3396ce7e00c1 --ec2-subnet-id subnet-c327759a --ec2-instance-type i3.large --multiplex scylla-artifacts.yaml

AMI_ID     : ami-0f620a0d5de7ea28a
KEYPAIR    : avocado-test-3a607926 -> /var/tmp/avocado-test-3a607926.pem
EC2_ID     : i-028e86d4c34bcf863
wait_until_exists....
wait_until_exists....
wait_until_exists....
wait_until_exists....
wait_until_running....

```