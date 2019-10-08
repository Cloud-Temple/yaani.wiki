# Yaani - Yet another Ansible Netbox inventory

Yaani is an ansible dynamic inventory script designed to source its data from the Netbox API. A configuration file written in YAML is used to describe the desired shape of the inventory. It can be used along with ansible when running a playbook, for example :
```
ansible-playbook -i yaani.py my-playbook.yml
```

It can also be used on a standalone basis, calling its cli options manually.
```
usage: yaani.py [-h] [-c CONFIG_FILE] [--list] [--host HOST]

optional arguments:
  -h, --help            show this help message and exit
  -c CONFIG_FILE, --config-file CONFIG_FILE
                        Path for script's configuration file. If None is
                        specified, default value is YAANI_CONFIG_FILE
                        environment variable or netbox.yml in the current dir.
  --list                Print the entire inventory with hostvars respecting
                        the Ansible dynamic inventory syntax.
  --host HOST           Print specific host vars as Ansible dynamic inventory
                        syntax.
```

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

### First step

When running yaani, a configuration file is needed. It is written in YAML format and will be loaded from the path in the environment variable YAANI_CONFIG_FILE. In case the variable is not set, it will be loaded from the default file netbox.yml in the current directory.

Everything is ready, let'go !

### Different cases

#### Case 1

Synopsis: I want to add all the devices in my netbox to my ansible inventory.
The configuration file takes a root key, 'netbox', and inside it, an 'api' key. Both theses keys are mandatory.
```yaml
netbox:
  api:
    url: "http(s)?://url.to.my.netbox.com"
```
The 'url' key is mandatory.

That's it. No host vars are loaded, the inventory is made of two groups, 'devices' and 'all', including respectively, all the devices, and all the hosts loaded by the inventory. In this case, the hold the same content.

