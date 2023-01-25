# Fortinet Fortigate firewall module

This module handles Fortinet Fortigate firewall.  
Java class : **fr.univrennes1.cri.jtacl.equipments.fortigate.FgFw**

It has been tested with the Fortigate firewall version 6.

### Retrieving the security management configuration

Lsfw uses an ad hoc tool writen in python which outputs rules and
objects in JSON format to a single file. Objects and are retrieved via
the Fortigate REST API.

See
<https://raw.githubusercontent.com/plamaiziere/lsfw/main/tools/fortigate/>

### Configuration

The configuration of this module is made by a XML file specifying:

- the policy used.
- a directory where external resources files can be loaded
- the network interfaces.
- the routes.

#### policy

policy is defined by the path to a JSON file containing rules and
objects (see the tool get-fortigate-policies above). policy is defined
using several \<fwpolicies\> XML entities.

    <fwpolicy filename="/path/to/policy.json" />

#### External resources

External resources files to be loaded must be located in a directory
specified by:

    <external directory="./path/to/resources/directory" />

The file name of an external resource is deduced from the URL of the
resource and must follow the convention below.

filename = hostname + "\_" + path striped of '/' characters

    Example : https://feodotracker.abuse.ch/downloads/ipblocklist.txt 
    => feodotracker.abuse.ch_downloadsipblocklist.txt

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

if present, lsfw handles the service's ip addresses or FQDN as
destination.

- UDP/TCP services
  - list of (source port range , destination port range)

<!-- -->

- ICMP services
  - address family (ipv6, ipv4), icmp type, icmp code

<!-- -->

- PROTOCOL IP services
  - protocol number

<!-- -->

- PROTOCOL ALL

<!-- -->

- Groups

#### Network objects

- Addresses
  - host, subnet / addresses ranges
  - FQDN address
  - external resources

:information_source:Lsfw does not handle wildcard FQDN object

<!-- -->

- Ip Pools

#### Policy routing rules

Lsfw handles the source interfaces, from, to, protocol, source ports and
destination ports fields. If a rule matches, the probe is routed to the
gateway IP address and the firewall rules are not evaluated.

If a rule matches partially, the probe is not routed and the probe is
killed with an error.

#### Firewall rules

Lsfw handles the source interfaces, destination interfaces, from, to,
services fields and the action of the rule. It does not handle the other
fields.

An implicit rule that drops all the trafic is added at the end of the
rules set.

#### Central SNAT rules

Lsfw handles the sources interfaces, destinations interfaces, from, to.
If a rule matches the source IP address of the probe is SNATed using the
first IP address of the ip pool of the rule. If a rule matches
partially, the probe is not SNATed.

Lsfw doesn't do any port translation.

### Configuration template

<https://raw.githubusercontent.com/plamaiziere/lsfw/main/doc/config/fortigate.xml>

### Equipment specific shell command

#### help

Displays a short help.

#### show network

show network \[network_name\]: without parameter, displays all the
checkpoint network objects. Or displays the network object
'network_name'.

#### show rules

show rules: displays the firewall rules set.

#### show policy-routes

show policy-routes: displays the policy routing rules set.

#### show snat-rules

show snat-rules: displays the central SNAT rules set.

#### show service

show service \[service_name\]: without parameter, displays all the
checkpoint services. Or displays the service 'service_name'.

#### xref

See [[Cross references|Equipment-Cross-references]].
