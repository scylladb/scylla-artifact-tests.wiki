```
sudo yum install pkgconfig gdb-gdbserver git -y
sudo pip install PyYAML stevedore simplejson fabric
curl https://raw.githubusercontent.com/avocado-framework/avocado/36lts/requirements.txt|grep -v libvirt > /tmp/avocado-requirements.txt
sudo pip install -r /tmp/avocado-requirements.txt
sudo pip install avocado-framework==36.4 --upgrade
```