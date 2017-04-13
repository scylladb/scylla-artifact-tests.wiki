1. Install avocado requirements (except libvirt)
```
curl https://raw.githubusercontent.com/avocado-framework/avocado/36lts/requirements.txt|grep -v libvirt > /tmp/avocado-requirements.txt
sudo pip install -r /tmp/avocado-requirements.txt
```
2. install avocado framework from pip
```
sudo pip install avocado-framework==36.4 --upgrade
```