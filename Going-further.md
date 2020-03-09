The configuration file of yaani is a YAML formatted file with 'netbox' as its root key.
The key holds a dict composed of three main parts:
- The api section
- The import section
- The render section

# The api section
| Key          | Type | Role | Mandatory |
|--------------|------|------|-----------|
| data_sources | dict |    a  | Yes       |
| data_sets    | list |      | Yes       |
| render       | dict |      | Yes       |
| transform    | list |      | No        |
|              |      |      |           |
|              |      |      |           |
|              |      |      |           |
|              |      |      |           |
The api section is the simplest part. It holds the information used to connect to netbox api.
FIXME

# The import section

FIXME

# The render section

FIXME

The render section is an array of objects having only a 'module' and a 'name' key.
