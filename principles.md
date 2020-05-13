# Principles

Yaani is used to dynamically generate and Ansible inventory from a collection of data sources.

First, it processes its configuration file. It is formatted in YAML and holds up to 4 sections.
They are processed in this order:
1 - data_sources
2 - data_sets
3 - render
4 - transform: optional

The first section is used to declare different sources of data. They are where Yaani fetch data from.

The second section is used to extract subsets of data from the previously declared data sources. Once extracted, the data sets can be merged and mapped together to produce different kinds of association. It is during that time that actual data extraction occurs in the data sources. For a very slow Netbox API, this step can be time consuming.

The third section describes how to render the data sets in the Ansible inventory.
It is possible to load specific host vars, group elements according to different criteria, and apply condition to exclude or include elements in the inventory.

The last section makes one able to apply its own custom python functions on the inventory rendered by Yaani before Ansible gets it. This may be useful for very specific needs.

## JQ

Yaani lies primarily on Pyjq, a binding to the JQ library that provides a powerful way of handling data.
All query pointing to data pieces inside sets and elements uses JQ format. It is strongly recommanded to get some JQ skills to exploit Yaani's potential.

## Data Sets

Data sets is one of the most important aspects of Yaani's features. This part of the configuration is like a cooking recipe involving 4 operations :
 - source: Used to extract data from a data source
 - filtering: Used to filter data from another set
 - merge: Used to merge several sets together
 - decoration: Used to attach elements of possibly different sets to an element in a main set.

Source and filtering are pretty straight forward to use.

### Merging

The merging philosophy here when merging several sets together (possible more thant two) is to have no more than one candidate per set.

Let's say I have two sets of data.
```json
[
	{
		"id": 1,
		"role": "element"
	},
	{
		"id": 2,
		"role": "element"
	}
]
```
```json
[
	{
		"elt_id": 1,
		"tenant": "TenantA"
	},
	{
		"elt_id": 2,
		"tenant": "TenantA"
	}
]
```

Merging works kind of the same as a database join. I want to use the key "id" in the first set and make it match the key "elt_id" in the second set. Merging will five the following output.

```json
[
	{
		"id": 1,
		"role": "element",
		"elt_id": 1,
		"tenant": "TenantA"
	},
	{
		"id": 2,
		"role": "element",
		"elt_id": 2,
		"tenant": "TenantA"
	}
]
```

If two elements of the first set have the same value for the 'id' key, the merge will fail. It must be non ambiguous.

In case, two elements should be merged together and have similar keys with different values, a tie break is performed, based on the configuration of the merge operation in the configuration file.

If no element of the one set matches an element in the other set, the element is taken as is and included in the resulting set.


### Decoration

