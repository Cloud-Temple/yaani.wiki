# Yaani - Yet another Ansible Netbox inventory

Yaani is an Ansible dynamic inventory script designed to source its data from the Netbox API. A configuration file written in YAML is used to describe the desired shape of the inventory. It can be used along with Ansible when running a playbook, for example :
```
Ansible-playbook -i yaani.py my-playbook.yml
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

## Environment variables

Yaani uses up to 4 environment variables:
 - YAANI_CONFIG_FILE: This variable is used to indicate to Yaani where is the configuration file you want to use. If not set, the default behaviour is to try to open netbox.yml in the current folder.
 - YAANI_MODULES_PATH: This variable indicates Yaani where are the custom python modules you may want to use when using the rendering feature (see case 8 above).
 - YAANI_NETBOX_URL: This variable is used when you do not define the API connection configuration in the configuration file. Yaani will try to check this variable as well as the next one to determine how to connect to Netbox API.
 - YAANI_NETBOX_TOKEN: like the previous variable, this one is used to determine which Netbox token must be used if the 'api' section is not defined in the configuration file.

## Getting started

### Installation

In order to install Yaani, you can clone the repository:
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

When running Yaani, a configuration file is needed. It is written in YAML format and will be loaded from the path in the environment variable YAANI_CONFIG_FILE. In case the variable is not set, it will be loaded from the default file netbox.yml in the current directory.

Everything is ready, let'go !

Depending on how you installed Yaani, there are basically two options:
 - You installed it by cloning it and installed the dependencies. You can point towards yaani.py when using ansible.
 - You installed it via pip. You can point towards yaani.py in the package dir or, simpler, add use a custom script that uses Yaani as a lib.
```python
#!/usr/bin/env python3
from yaani import yaani
import sys

if __name__ == '__main__':
    yaani.cli(sys.argv)
```

### Different cases

#### Case 1

__Synopsis__: I want to add all the devices in my netbox to my Ansible inventory.

Let's build the configuration file !
It takes a root key, "netbox", and inside it, an "api" key. Both theses keys are mandatory.
```yaml
netbox:
  api:
    url: "http(s)?://url.to.my.netbox.com"
```
The "url" key is mandatory as well.

*__Tips__: Yaani uses the Pynetbox projet to interact with netbox API (see project homepage at https://github.com/digitalocean/pynetbox). The whole content of the "api" section in the configuration file is directly passed to Pynetbox Api class consructor. Hence, it is good to note that every args accepted by Pynetbox API class constructor is accepted by Yaani (see https://pynetbox.readthedocs.io/en/latest/).*

That's it. We configured the "api" section. And that's enough. No host vars are loaded, the inventory is made of two groups, "devices" and "all", including respectively, all the devices, and all the hosts loaded by the inventory. In this case, the hold the same content.

*__Tips__: The default behaviour is to fetch all devices.*

Since v1.1, the 'api' section in the configuration file is not mandatory anymore. If it is not included in the configuration file, Yaani will try to load API url and token from the environment variables : YAANI_NETBOX_URL and YAANI_NETBOX_TOKEN.
Please note that this only allows to pass URL and TOKEN arguments, the other API connection options are not available with this method.
In case, the 'api' section is absent from the configuration file and the YAANI_NETBOX_URL environment variable is not set, the script will exit with a specific error code.

#### Case 2

__Synopsis__: Actually, I need a little more information in my inventory. The devices must have their primary ip set in a host variable called "ip". In case they have no such IP, just set "ip" to null.

Previously, we saw we have to set the API connection information.
```yaml
netbox:
  api:
    url: "http(s)?://url.to.my.netbox.com"
```
Now, let's add the "import" section which allows a user to describe what must be imported from netbox.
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
First, consider "dcim" and "devices". Yaani uses the Pynetbox project to handle interactions with netbox API. To determine which API endpoints must be targetted, it uses theses keys ("dcim" and "devices"):
 - "dcim" stands for the netbox application
 - "devices" stands for the type of element.

In the end, this will lead to a call to : ```http(s)?://url.to.my.netbox.com/api/dcim/devices/```

We can generalize this as every http(s)?://url.to.my.netbox.com/api/APP/OBJECT/ we want:
 - ```virtualization```/```virtual-machines```
 - ```dcim```/```racks```
 - ```whatever```/```wewant```
The only rule to respect is:
"The app name (dcim, virtualization, etc.) holds one key per object type we want (virtual-machines, devices, etc.)".
Obviously, it must match netbox structure.
For example: ```virtualization/devices/``` will not be valid and will raise an error from Pynetbox.


Secondly, "host_vars" is the section used to describe the host vars we want to create. It is an array as the order of variable declarations may be meaningful.
Each item is a one-key dict:
 - The key is the name of the variable we want to make available in Ansible host vars.
 - The value is a jq query (project homepage https://stedolan.github.io/jq/) used to select the information we want in the JSON object returned by netbox API.

That's it, your inventory includes every devices you have in netbox, with their primary ip, should there be some.

#### Case 3

__Synopsis__: I would like to have my devices grouped. Indeed, I want a group per tag and per device role, including the proper devices.

Ok, let's introduce the "group_by" feature. Starting from the previous example, we have the following configuration.
```yaml
netbox:
  api:
    url: "http(s)?://url.to.my.netbox.com"
  import:
    dcim:
      devices:
        host_vars:
          - ip: .primary_ip.address
        group_by:
          - .device_role.name
          - .tags
```

We then add the group_by feature. It is added on the same level as host_vars and is a list. We specify which variables should be used to group elements using jq queries on the output of netbox API (we shall see a little further how to take other variables into account).

Here, we use:
 - '.device_role.name': jq will resolve this to the device role name
 - '.tags': jq will resolve this a the list of tags of the device. Since it is a list, every value in it will be used to create a new group and to add the current device in it.

__Example__:
*A device which role name is "backbone" and tags are ["tor", "hosting"], will be available in groups backone, tor and hosting.*

*__Attention__: Keep in mind, that whatever you do, an element is always stored by default in two groups: the "all" group, and the group corresponding to its type (devices, prefixes, etc.)*

#### Case 4

__Synopsis__: Yeah that's cool. But I would like to import racks also, with their site as hostvars and group them by tags. But some of the tags might overlap with devices tags... And also, I appears that Ansible does not like IP with SNM as CIDR notation..

No problem. Let's add the racks and a few fixes.
```yaml
netbox:
  api:
    url: "http(s)?://url.to.my.netbox.com"
  import:
    dcim:
      racks:
        group_prefix: "racks_"
        group_by:
          - .tags
        host_vars:
          - site: .site.name
      devices:
        host_vars:
          - ip: .primary_ip.address // "" | sub("/[0-9]+"; "")
        group_by:
          - .device_role.name
          - .tags
```

This allows us to have racks loaded with their site name in the host var "site". Moreover, they are grouped by tags.
Please pay attention to the "group_prefix" statement. It is a string that will be added in front of every group created to hold racks. So if the tag, say "hosting", was common to both devices and racks, they would not be mixed together in the same group:
 - Devices would be inserted in the group "hosting"
 - Racks would be inserted in the group "racks_hosting"

*__Tips__: Keep in mind that a group name is unique. Grouping elements using values that might overlap will lead to having several kinds of elements in one group. To avoir this, you can use "group_prefix"*

You may have noticed the "host_vars" of devices has been modified. The jq query now replace a given regex in the IP by nothing. "/[0-9]+" matches the CIDR SNM and remove it. The '// ""' is a fallback value in case .primary_ip is null before applying the sub function. For further information, see the jq project homepage https://stedolan.github.io/jq/.

Now Ansible shall be ok.

#### Case 5

__Synopsis__: Okay. What if I want to group elements according to a variable I created in hostvars. It is not available in netbox output, how do I do ?

Ok, now we introduce the notion of namespace. There are three of them in Yaani. But for now, we only have seen two of them :
 - import namespace: What netbox API returned
 - build namespace: The variables you described in the "host_vars" section.

When you use a jq query, you can specify in which namespace you want you query to be resolved.

In the previous configuration file, all jq queries are resolved in the import namespace, it is the default behaviour.
```yaml
netbox:
  api:
    url: "http(s)?://url.to.my.netbox.com"
  import:
    dcim:
      racks:
        group_prefix: "racks_"
        group_by:
          - .tags
        host_vars:
          - site: .site.name
      devices:
        host_vars:
          - ip: .primary_ip.address // "" | sub("/[0-9]+"; "")
        group_by:
          - .device_role.name
          - .tags
```

To target another one, just add the following particles in front of the query:
```[bis]#```

For example:
 - ```b#.site``` is resolved in the build namespace
 - ```i#.tags``` or ```.tags``` is resolved in the import namespace

So, if you want to group racks by site, you could use either:
```yaml
...
  import:
    dcim:
      racks:
        group_prefix: "racks_"
        group_by:
          - .tags
          - .site.name # or i#.site.name
        host_vars:
          - site: .site.name
```
or
```yaml
...
  import:
    dcim:
      racks:
        group_prefix: "racks_"
        group_by:
          - .tags
          - b#.site
        host_vars:
          - site: .site.name
```
*(Since the "site" variable is declared in "host_vars")*

Finally, we have the following configuration:
```yaml
netbox:
  api:
    url: "http(s)?://url.to.my.netbox.com"
  import:
    dcim:
      racks:
        group_prefix: "racks_"
        group_by:
          - .tags
          - b#.site
        host_vars:
          - site: .site.name
      devices:
        host_vars:
          - ip: .primary_ip.address // "" | sub("/[0-9]+"; "")
        group_by:
          - .device_role.name
          - .tags
```

#### Case 6

__Synopsis__: I have a looot of devices in netbox. What if I am only interested by some of them, say those with role_id set to 4, and want to reduce execution time ?

It's ok, you can add the "filters" array wich holds dicts which arguments are directly given to Pynetbox at the time it gets elements from Netbox.
```yaml
netbox:
  api:
    url: "http(s)?://url.to.my.netbox.com"
  import:
    dcim:
      racks:
        group_prefix: "racks_"
        group_by:
          - .tags
          - b#.site
        host_vars:
          - site: .site.name
      devices:
        filters:
          - role_id: 4
        host_vars:
          - ip: .primary_ip.address // "" | sub("/[0-9]+"; "")
        group_by:
          - .device_role.name
          - .tags
```
You can add more keys to the filters item dicts, but keep in mind that it is quite equivalent to adding extra conditions at the end of the API URL when using a tool like cURL. The arguments must be accepted in Netbox API docs. For a complete view of what parameters can be passed to Pynetbox, check the Netbox API documentation.

For each dict in "filters" array, a request to Netbox API is performed.

For example:
```yaml
filters:
 - role_id: 4
   site_id: 1
 - role_id: 4
   site_id: 2
```

A first call to netbox shall be performed and return devices with site_id set to 1 and role_id set to 4. The second call returns devices with site_id set to 2 and role_id set to 4.

#### Case 7

__Synopsis__: What if I want to link netbox elements together in the same way a database join operation works ? For example, what if I want every device to have all of its interfaces in a dict indexed by interface name, and all IPs of each interface in a dict included in the interface ?

Ok, we get into more complex stuffs. It is possible, but it is not easy to explain in simple terms.

All of this can be achieved with the sub-import feature and its namespace.
Here is the configuration file to achieve what is needed.

```yaml
netbox:
  api:
    url: "http(s)?://url.to.my.netbox.com"
  import:
    dcim:
      racks:
        group_prefix: "racks_"
        group_by:
          - .tags
          - b#.site
        host_vars:
          - site: .site.name
      devices:
        filters:
          - role_id: 4
        host_vars:
          - ip: .primary_ip.address // "" | sub("/[0-9]+"; "")
          - interfaces: s#.interfaces
        group_by:
          - .device_role.name
          - .tags
        sub_import:
          - stack: interfaces.ip_addresses
            vars:
              - interfaces:
                  application: dcim
                  type: interfaces
                  index: name
                  filter:
                    device_id: .id # Here, .id refers to .id in the import statement
              - ip_addresses:
                  application: ipam
                  type: ip-addresses
                  index: address
                  filter:
                    interface_id: .id # Here, .id refers to .id in the parent "interface"
```

The sub-import feature allows one to describe a nested dict structure and to fetch every element of the structure from Netbox, joining elements together by selecting the proper variables.

In the configuration, it is an array on the same level as "group_by" and "host_vars". Every item is built the same way and consists of two keys:
 - "vars" which includes definition of several variables
 - "stack" which represents the desired model of nested dicts

Each variable present in the "stack" string (separated by dots) is resolved according to its definition in the "vars" dict. The definition includes:
 - The application and type to get to deduce the Netbox API endpoint to target
 - The key to use as an index in the dict that will hold the fetched elements
 - A filter dict used to join the elements together selecting the proper variables

In this case, we see two variables "interfaces" and "ip_addresses". Both these variables have a parent, "interfaces" has the import statement as its parent and "ip_addresses" has "interfaces" as its parent.

Yaani resolves a variable by retrieving the corresponding elements in Netbox (dcim/interfaces, dcim/ip-addresses, etc.) and filtering according to what is in "filter".
In "filter", the key "device_id" is passed to Pynetbox along with the value of the jq query resolved in the parent. Once the elements has been fetched, it is added in the sub-import namespace (accessible via s#) in the key named after the variable.
Then it goes to the next variable to resolve ("ip_addresses"), and store the result in each interface in the key "ip_addresses"

For example, the above sub-import configuration will lead to have the following kind of sub-import namespace:
```yaml
{
  "interfaces": {
    "en0": {
      "name": "en0",
      "whatever-key": "whatever-value",
      "ip_addresses": {
        "10.0.0.0/24": {
          "address": "10.0.0.0/24",
          "whatever": "whatever"
        },
        "10.0.0.1/24": {
          "address": "10.0.0.1/24",
          "whatever": "whatever"
        }
      }
    },
    "en1": {
      "name": "en1",
      "whatever-key": "whatever-value",
      "ip_addresses": {
        "10.1.0.0/24": {
          "address": "10.1.0.0/24",
          "whatever": "whatever"
        },
        "10.2.0.1/24": {
          "address": "10.2.0.1/24",
          "whatever": "whatever"
        }
      }
    }
  }
}
```

Please note that the execution order when Yaani treats an element is :
 1 - Execute sub-import
 2 - Execute host-vars loading
 3 - Execute group-by

Once the sub-import statements have been resolved, they are available in the sub-import namespace and can be loaded at hostvars resolution.

```yaml
...
host_vars:
  - ip: .primary_ip.address // "" | sub("/[0-9]+"; "")
  - interfaces: s#.interfaces
...
```

#### Case 8

__Synopsis__: I would like to apply some python code of mine on the inventory before it is dumped in JSON. Is this possible ?

To achieve this, you can use the "render" section in the configuration file which is on the same level as "import".
```yaml
render:
  - module: custom
    name: custom_func1
```

If a "render" section is configured, Yaani will try to load user python modules from the dir specified in YAANI_MODULES_PATH environment variable. If the variable is not set, Yaani will try to find the modules/ dir in the current working directory.

The "render" section is an array of dict. They have two keys:
 - "module" which is the custom script file in which the user function must be loaded
 - "name" which specifies the function that must be applied to the inventory

For example, let's say the user has the python script file called "custom.py" in the modules/ in the current dir.

```shell
.
└── modules
    └── custom.py

```

The file includes the following script
```python
def func1(inv):
  inv["custom_group"] = ["host_a", "host_b"]
  return inv

def func2(inv):
  for h in inv["custom_group"]:
    # do something
    pass
  return inv
```

The user wants to have them applied in the following order:
  1 - func1
  2 - func2

Given the following configuration, Yaani will load the user module and apply func1 on the inventory, given as an argument, and will give the result to func2 as an argument.

```yaml
render:
  - module: custom
    name: func1
  - module: custom
    name: func2
```

*__Tips__: A user function must take one argument which is the inventory*

## Error codes

Here are the different errors you may encounter while using Yaani.

### Code 1
```
BAD_PYNETBOX_API_ARGS = {
    "msg": "The arguments given for Netbox API connection are incorrect",
    "code": 1
}
```
This error may be encountered if a connection to the Netbox API is not possible given the user parameters.


### Code 2
```
CANNOT_OPEN_CONFIG_FILE = {
    "msg": "Cannot open configuration file.\n{}",
    "code": 2
}
```

If the configuration file cannot be found, the returned error code is 2.

### Code 3

```
CANNOT_PARSE_CONFIG_FILE = {
    "msg": "Unable to parse configuration file: \n{}",
    "code": 3
}
```

This error is raised if the configuration file is not well formatted. Basically, this is triggered by the pyYaml module.

### Code 4

```
BAD_CONFIG_FILE_STRUCTURE = {
    "msg": "The configuration file is wrongly structured: \n{}",
    "code": 4
}
```

The validation of the configuration file is done using Jsonschema. In case the structure of the configuration does not match the required structure, this error is returned.


### Code 5

```
CANNOT_COMPUTE_GEN_ID = {
    "msg": (
        "The id key is not present in an unnamed host. "
        "Generic identifier cannot be computed \n"
    ),
    "code": 5
}
```

When Yaani handles a host from Netbox with no name, it will compute an id based on its type and its Netbox ID. If the object has no ID, it is not possible to handle it. Hence, an error code of 5 is returned by Yaani.

### Code 6

```
BAD_API_ENDPOINT = {
    "msg": "The netbox api endpoint {}/{}/ could not be found.",
    "code": 6
}
```
This error is never triggered. It will soon be removed.

### Code 7

```
CUSTOM_MODULE_NOT_IMPORTED = {
    "msg": "The custom module {} could not be imported.",
    "code": 7
}
```

When using the rendering feature, a user custom module must be imported. If this import is not possible, this error is raised.

### Code 8

```
CUSTOM_MODULE_NOT_FOUND = {
    "msg": "The custom module {} could not be found: \n{}",
    "code": 8
}
```

When using the rendering feature, a user custom module must be imported. If the specified module file cannot be found, this error is raised.

### Code 9

```
CUSTOM_FUNC_NOT_FOUND = {
    "msg": (
        "The custom function {} could not be found in the custom "
        "module {}"
    ),
    "code": 9
}
```

The rendering feature requires a user to specify both the module path as well as a function name to apply to the inventory. If the specified function name cannot be found, this error is raised.

### Code 10

```
CUSTOM_ARGS = {
    "msg": "Could not parse custom module and function names",
    "code": 10
}
```

When using the render feature, one must specify both a module and a function name to apply to its inventory before it is returned by Yaani. If one of the arguments if not specified, this error is raised. This most likely never happen as the configuration validation should fail earlier.

### Code 11

```
JQ_PROCESSING = {
    "msg": "An error occured with the following jq query: {}\n{}",
    "code": 11
}
```

If a JQ query is not well formatted or not adapted, the JQ lib raises an error and Yaani returns the error code 11.
To investigate this, check your JQ queries.

### Code 12

```
CUSTOM_EXECUTION_FAILED = {
    "msg": "An error occured during custom function {} execution: \n{}",
    "code": 12
}
```

When using the rendering feature, the user custom function execution may fail. In such case, this error is raised.

### Code 13

```
BAD_SI_KEY = {
    "msg": (
        "Bad key '{}' in sub-import section. Variable not defined in "
        "sub_import['vars'] section."
    ),
    "code": 13
}
```

The sub-import feature allows one to declare sub-import groups. If a variable name is used in the path string but not defined locally in the sub-import vars, this error is raised.

### Code 14

```
NON_UNIQUE_SI_VALUE = {
    "msg": (
        "The key '{}', specified as an sub-import index key, leads to a "
        "non unique value. Each key of the resulting dict must be "
        "unique. Try using a different variable name as index."
    ),
    "code": 14
}
```

The sub-import features retrieves elements from Netbox and returns nested structures. A different level, such a structure may be a dict. In this case, some properties of the elements in the dict are used as keys, that must be unique. If the chosen property leads to duplicate values, it cannot be used for indexing, raising this error.

### Code 15

```
NO_API_CONFIGURATION = {
    "msg": "The Netbox API configuration is missing",
    "code": 15
}
```

As it is possible to omit the 'api' configuration section in the configuration file in order to fall back to environment variables, a user forgetting to set his environment variables shall lead to an essential configuration section missing. This error is raised in such a case.

