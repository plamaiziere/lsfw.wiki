# Checkpoint firewall module R80

This module handles Checkpoint firewall R80.  
Java class : **fr.univrennes1.cri.jtacl.equipments.checkpointR80.CpFw**

It has been tested with the Checkpoint ASA 12600 firewall (via a
security management console "smart").

### Retrieving the security management configuration

Since Check Point R80, the tool cpdb2web is not any more available and
we have to rely on Checkpoint API to retrieve rules and objects. Lsfw
uses an ad hoc tool writen in python which outputs rules and objects in
JSON format to a single file.

See
<https://raw.githubusercontent.com/plamaiziere/lsfw/main/tools/checkpoint/get-ckp-policies/>

### Configuration

The configuration of this module is made by a XML file specifying:

- the policy used.
- the name of the gateway.
- the network interfaces.
- the routes.

#### policy

policy is defined by the policy name and the path to a JSON file
containing rules and objects (see the tool get-ckp-policies above).
policy is defined using several \<fwpolicies\> XML entities.

    <fwpolicy name="policy name" filename="/path/to/policy.json" />

The policy name must match the name of the policy defined in the smart
console.

#### gateway name

The gateway name defines the gateway applied on the "install on" part of
the a rule on the firewall rules set.

    <gatewayName name="name of the gateway" />

#### Interfaces declaration

Interfaces are defined using an \<iface\> XML entity, specifying:

- the name of the interface (such as 'eth0').
- the free comment of the interface.
- IP address and network of the interface.

<!-- -->

    <iface name="name" comment="some text" ip="ipaddress" network="networkaddress" />

To add an IP address to an interface, use several \<iface\> entities
with the same name for the interface (comment is then optional).
Example:

    <iface name="eth0" comment="internal" ip="192.168.1.1" network="192.168.1.0/24" />
    <iface name="eth0" ip="192.168.2.1/24" />

#### Routes declaration

Routes can be added using the [[Common routing options|Equipment-Common-Routing]]

### Features

#### Layers

A layer is a container for firewall rules. A layer can be called from
the root layer (ie the main layer) by a rule. The root layer is defined
by the name of the policy + " Security".

#### Services objects

- TCP services
  - source port, destination port, "in Any"
- UDP services
  - source port, destination port, "in Any"
- ICMP services
  - address family (ipv6, ipv4), icmp type, icmp code
- Groups
- Other services
  - the advanced expression of this service's type is not handled, only
    the protocol is checked
  - protocol, "in Any"
- service "Any"

##### Unhandled services objects

- Compound TCP
- Citrix TCP
- RPC
- DCE-RPC

If an unhandled service could match in a rule, the result of a firewall
rule will be 'MAY'.

#### Network objects

- Nodes
  - IP address
- Networks
  - IP address/netmask, flag allow broadcast
- Groups
  - group and group with exclusion
- Address Ranges
  - first address, last address of the range
- IPv6
  - ipv6 host or network

##### Unhandled network objects

- Check Point
- Dynamic Objects

If an unhandled network object could match in a rule, the result of a
firewall rule will be 'MAY'.

#### Firewall rules

Lsfw handles the from, to, services fields and the action of the rule.
It takes care of the field "install on" to check if the rule is applied
on this gateway.  
It does not handle the other fields (VPN, Target, ...).

An implicit rule that drops all the trafic is added at the end of the
rules set.

Lsfw does not handle implied checkpoint rules.

### Configuration template

<https://raw.githubusercontent.com/plamaiziere/lsfw/main/doc/config/checkpoint.xml>

### Equipment specific shell command

#### help

Displays a short help.

#### show network

show network \[network_name\]: without parameter, displays all the
checkpoint network objects. Or displays the network object
'network_name'.

#### show rules

show rules: displays the firewall rules set.

#### show service

show service \[service_name\]: without parameter, displays all the
checkpoint services. Or displays the service 'service_name'.

#### xref

See [[Cross references|Equipment-Cross-references]].
