# Yaani - Yet another Ansible Netbox inventory

Yaani is an Ansible dynamic inventory script designed to source its data from of collection of data sources including Netbox API. A configuration file written in YAML is used to configure how the inventory must be populated and rendered.

It is mainly based on 2 libraries. We use Pynetbox (https://github.com/digitalocean/pynetbox) to handle communication with Netbox API. Netbox API configuration arguments from Yaani configuration file are basically given to Pynetbox.
The second library is Pyjq (https://pypi.org/project/pyjq/) which is a binding for the Jq project (https://stedolan.github.io/jq/). It provides a very efficient way to handle data and is widely used in Yaani configuration file.

It is required to have basic knowledge of Ansible to understand how to use Yaani.
It is also strongly recommanded to learn about Jq basics to exploit the potential of Yaani.

#####

Bringing automation in your network infrastructure is not an easy task to achieve. You have to face the problem of having multiple sources of truth, using several tools to keep the information that is essential to your business. And even with a pretty clean data repository, you need to feed your scripts and tools with specifically formatted data. That is especially true durint the transition between an environment and another.

Yaani is an Ansible dynamic inventory script written in Python. It stands for Yet Another Ansible Netbox Inventory because it was meant to work with Netbox API as its data source.
It is now able to cross-check data from multiple data sources and to refactor the data structure in order to provide a dynamically generated Ansible compliant inventory.

It is based primarily on JQ filtering language in order to provide a powerful and flexible way to achieve data handling.

## Prerequesites

As Yaani provides a way to work with Ansible, it includes features concerning Ansible inventories, like groups and host vars. It is hence necessary to have a basic understanding of Ansible inventories in order to fully understand how to use Yaani.

A library that is widely used here is Pyjq (https://pypi.org/project/pyjq/), which is a binding to the JQ project (https://stedolan.github.io/jq/). This library provides a very practical query language to handle JSON like data structures. There are several values in the configuration file of Yaani that are meant to contain JQ filter.

As it is a quite powerful way to handle data, learning the basics of JQ doest not only helps understand how to use Yaani but makes one able to perform quite complex data refactoring and hence extends Yaani's potential.

To sum it up, it is required to learn about the basics of both JQ and Ansible for a comfortable approach of Yaani.

## Installation

In order to install Yaani, you can clone the repository:
```
git clone https://github.com/Cloud-Temple/yaani.git
```

and install its dependencies:
```
make install
```

## Requirements

All the requirements are provided in the requirements.txt file in a pip freeze fashion.

## Tests

Yaani comes with a test suite. To run the tests, you can run:
```
make test
```
