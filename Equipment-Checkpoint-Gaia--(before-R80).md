# Checkpoint firewall module

This module handles Checkpoint firewall before R80.  
Java class : **fr.univrennes1.cri.jtacl.equipments.checkpoint.CpFw**

It has been tested with the Checkpoint ASA 12600 firewall (via a
security management console "smart").

### Retrieving the security management configuration

Lsfw uses the files exported from the SMC by the Checkpoint tool [Web
Visualisation
Tool](https://supportcenter.checkpoint.com/supportcenter/portal?eventSubmit_doGoviewsolutiondetails=&solutionid=sk64501)

     cpdb2web -s smart_host -u user -p password -o %TMP_PATH%

Should output several XML files in the %TMP_PATH%.

lsfw uses the files:

- services.xml : services.
- networks_objects.xml : networks objects.
- \*\_Policy.xml : firewall rules.

### Configuration

The configuration of this module is made by a XML file specifying:

- the gateway name.
- the path to the XML services file.
- the path to the XML networks file.
- the path to the XML policies file.
- the declaration of the interfaces.
- the network interfaces.
- the routes.

#### gateway name

The gateway name defines the gateway applied on the "target" part of the
a rule on the firewall rules set.

    <gatewayName name="name of the gateway" />

#### services files

services files are defined using several \<services\> XML entities
specifying the path of the file to read. Several files can be used to
override previous services declarations, or to add new one.

    <services filename="/path/to/services.xml" />
    <services filename="/path/to/my_services.xml" />

#### networks objects files

networks objects files are defined using several \<network_objects\> XML
entities specifying the path of the file to read. Several files can be
used to override previous network objects declarations, or to add new
one.

    <network_objects filename="/path/to/network_objects.xml" />
    <network_objects filename="/path/to/my_network_objects.xml" />

#### firewall policies

Firewall policies are defined using one \<fwpolicies\> XML entity
specifying the path of the file to read. Only one file can be specified.

    <fwpolicies filename="/path/to/policies.xml" />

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
It takes care of the field “targets” to check if the rule is applied on
this gateway.  
It does not handle the other fields (VPN, Target, ...). As lsfw does not
handle the target, all the rules of the policy are applied to the lsfw's
pseudo equipment.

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
