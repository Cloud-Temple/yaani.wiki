# Yaani - Yet another Ansible Netbox inventory

Yaani is an ansible dynamic inventory script designed to source its data from the Netbox API. A configuration file written in YAML is used to describe the desired shape of the inventory. It can be used along with ansible when running a playbook, for example :
```
ansible-playbook -i yaani.py myplaybook.yml
```

It can also be used on a standalone basis, calling its cli options manually.

## Getting started

### Installation

In order to install yaani, you can clone the repository:
```
git clone https://github.com/Cloud-Temple/yaani.git
```

and install its dependencies:
```
make install
```

In case make is not installed, simply run:
```pip3 install -r requirements.txt```


### Requirements

All the requirements are provided in the requirements.txt file in a pip freeze fashion.

### First Use




