# install avocado 36.4

```
sudo yum install epel-release -y; sudo yum install -y gcc openssl-devel python-devel python2-pip libvirt libvirt-devel pkgconfig gdb-gdbserver git && sudo pip install -r https://raw.githubusercontent.com/avocado-framework/avocado/36lts/requirements.txt && sudo pip install avocado-framework==36.4

# test
avocado --version
avocado run /bin/true

# install avocado-ec2
git clone https://github.com/amoskong/avocado-ec2
cd avocado-ec2
git checkout -b branch-scylladb origin/branch-scylladb
sudo make install