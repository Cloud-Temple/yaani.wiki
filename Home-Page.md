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

__Synopsis__: I want to add all the devices in my netbox to my ansible inventory.

Let's build the configuration file !
It takes a root key, 'netbox', and inside it, an 'api' key. Both theses keys are mandatory.
```yaml
netbox:
  api:
    url: "http(s)?://url.to.my.netbox.com"
```
The 'url' key is mandatory as well.

*__Tips__: Yaani uses the pynetbox projet to interact with netbox API (see project homepage at https://github.com/digitalocean/pynetbox). The whole content of the 'api' section in the configuration file is directly passed to pynetbox Api class consructor. Hence, it is good to note that every args accepted by pynetbox API class constructor is accepted by yaani (see https://pynetbox.readthedocs.io/en/latest/).*

That's it. We configured the 'api' section. And that's enough. No host vars are loaded, the inventory is made of two groups, 'devices' and 'all', including respectively, all the devices, and all the hosts loaded by the inventory. In this case, the hold the same content.

*__Tips__: The default behaviour is to fetch all devices.*

#### Case 2

__Synopsis__: Actually, I need a little more information in my inventory. The devices must have their primary ip set in a host variable called "ip". In case they have no such IP, just set "ip" to null.

Previously, we saw we have to set the url connection information.
```yaml
netbox:
  api:
    url: "http(s)?://url.to.my.netbox.com"
```
Now, let's add the 'import' section which allows a user to describe what must be imported from netbox.
We get this final configuration file.
```yaml
netbox:
  api:
    url: "http(s)?://url.to.my.netbox.com"
  import:
    dcim:
      devices:
        host_vars:
          - ip: .primary_ip.address
```
Ok, let's take a look. At first glance, we can see some nested dicts (dcim, devices, host_vars).
First, consider 'dcim' and 'devices'. Yaani uses the pynetbox project to handle interactions with netbox API. To determine which API endpoints must be targetted, it uses theses keys ('dcim' and 'devices'):
 - 'dcim' stands for the netbox application
 - 'devices' stands for the type of element.

In the end, this will lead to a call to : ```http(s)?://url.to.my.netbox.com/api/dcim/devices/```

*__Tips__: We can generalize this as every http(s)?://url.to.my.netbox.com/api/APP/OBJECT/ we want:
 - virtualization/virtual-machines/
 - dcim/racks
 - whatever/wewant
The only rule to respect is: *"The app name (dcim, virtualization, etc.) holds one key per object type we want (virtual-machines, devices, etc.)".*
Obviously, it must match netbox structure. For example: virtualization/devices/ will not be valid and will raise an error from pynetbox.*


Secondly, 'host_vars' is the section used to describe the host vars we want to create. It is an array as the order of variable declarations may be meaningful.
Each item is a one-key dict:
 - The key is the name of the variable we want to make available in ansible host vars.
 - The value is a jq query (project homepage https://stedolan.github.io/jq/) used to select the information we want in the JSON object returned by netbox API.

That's it, your inventory includes every devices you have in netbox, with their primary ip, should there be some.

#### Case 3



