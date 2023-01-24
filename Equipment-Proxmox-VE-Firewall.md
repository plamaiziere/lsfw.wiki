# Proxmox VE Firewall module

This module handles Proxmox VE Firewall on proxmox guests.  
Java class : **fr.univrennes1.cri.jtacl.equipments.proxmox.PxHost**

It has been tested with the Proxmox VE firewall version 7.

The Proxmox VE Firewall is a peculiar case of lsfw equipment. It is
managed by two lsfw pseudo equipments: one Proxmox host, and several
proxmox guests.

### Proxmox host

The proxmox host handles the cluster-wide firewall (proxmox file
/etc/pve/firewall/cluster.fw) and creates the Proxmox guests (Virtual
machine) asociated to this host. It does not have any interface and so
does not appear in the lsfw's topology and does not do any firewalling
by itself.

#### Host Configuration

The configuration of this equipment is made by a XML file specifying:

- the cluser-wide firewall policy file (proxmox file
  /etc/pve/firewall/cluster.fw).
- a disk directory containing the Proxmox guests associated to this
  host.

##### policy

policy is defined by the path to the proxmox cluster-wide firewall file.

    <policy filename="/path/to/cluster.fw" />

##### guests directory

a disk directory containing the lsfw configuration files of the guests
associated to this host.

    <guests directory="./guests" />

The promox host searches all the .xml files in this directory and, for
each file, creates a proxmox guest equipment. The name of the guest is
the filename of the guest (whithout .xml) concatenated to the name of
the host, separated by a point "." See the Promox guest section of this
documentation for the format of the lsfw configuration file for a guest.

##### Configuration template

<https://raw.githubusercontent.com/plamaiziere/lsfw/main/doc/config/proxmox-host.xml>

#### Guest Configuration

The configuration of this equipment is made by a XML file specifying:

- the guest (virtual machine) firewall policy file (proxmox file
  /etc/pve/firewall/\<VMID\>.fw).
- the interfaces of this equipment.
- the routes of this equipment.

##### policy

policy is defined by the path to the proxmox VM firewall file. This path
is **relative** to the guest directory specified in the host.

    <policy filename="./999.fw" />

##### Interfaces declaration

Interfaces are defined using an \<iface\> XML entity, specifying:

- the name of the interface (such as 'eth0').
- the free comment of the interface.
- IP address and network of the interface.

<!-- -->

    <iface name="name" comment="some text" ip="ipaddress" network="networkaddress" />

To add an IP address to an interface, use several \<iface\> entities
with the same name for the interface (comment is then optional).
Example:

    <iface name="net0" comment="proxmox virtual interface" ip="192.168.1.1" network="192.168.1.0/24" />
    <iface name="net0" ip="192.168.2.1/24" />

##### Routes declaration

Routes can be added using the [[Common routing options|Equipment-Common-Routing]]

##### Configuration template

<https://raw.githubusercontent.com/plamaiziere/lsfw/main/doc/config/proxmox-guest.xml>

### Features

#### \[OPTIONS\]

- enable: if false there is no filtering and the result is ACCEPT for
  all.
- policy_in: if ACCEPT, lsfw adds an implicit "IN ACCEPT" rule at the
  end of the ruleset. Else lsfw adds an implicit "IN DROP" rule at the
  end of the ruleset. (Default is ACCEPT)
- policy_out: if ACCEPT, lsfw adds an implicit "OUT ACCEPT" rule at the
  end of the ruleset. Else lsfw adds an implicit "OUT DROP" rule at the
  end of the ruleset. (Default is ACCEPT)

#### \[ALIASES\]

Aliases are declared at the cluster level or at the VM level in the
ALIASES section. At the VM level an alias can be overridden. aliases can
be used in IPSET or in rule.

Lsfw does not handle predefined aliases like "local_network".

#### \[IPSET\]

Ipsets are declared at the cluster level or at the VM level in \[IPSET
\<name\>\] section. At the VM level an ipset can be overridden. ipsets
can be used in rule.

#### \[GROUP\]

Groups rules are declared at the cluster level or at the VM level in
\[GROUP \<name\>\] section. At the VM level a group can be overridden. A
group can be called using the rule "GROUP \<name\>"

#### \[ RULES \]

Rules are declared at the VM level only in the \[RULES\] section, lsfw
ignores rules at the cluster level.

Lsfw should handle all the rule's options (see
<https://pve.proxmox.com/pve-docs/chapter-pve-firewall.html#_firewall_rules>).
Lsfw does not handle macro rule.

### Equipment specific shell command

#### help

Displays a short help.

#### show alias

show alias \[alias_name\]: without parameter, displays all the proxmox
aliases. Or displays the alias 'alias_name'.

#### show ipset

show ipset \[ipset_name\]: without parameter, displays all the proxmox
ipsets. Or displays the ipset 'ipset_name'.

#### show rules

show rules \[group_name\]: displays the firewall rules set. If
group_name is specified, displays the rules of the security group
'group_name'.

#### xref

See [[Cross references|Equipment-Cross-references]].
