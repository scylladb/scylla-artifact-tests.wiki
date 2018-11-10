### Update avocado repo:
sudo curl https://avocado-project.org/data/repos/avocado-el.repo -o /etc/yum.repo.d/avocado-el.repo

### Clean old avocado
sudo rm -rf /usr/lib/python2.7/site-packages/avocado*

### Install latest Avocado
sudo yum install python2-avocado*

### run artifact-tests
sudo avocado run scylla-artifacts.py --show-job-log --mux-yaml scylla-artifacts2.yaml

----
stable branch: https://github.com/avocado-framework/avocado/tree/52lts

$ sudo yum --showduplicates list python2-avocado
$ sudo yum install python2-avocado.*-52.1-6.el7
