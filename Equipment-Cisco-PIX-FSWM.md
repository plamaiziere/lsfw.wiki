# Cisco PIX/FWSM module

This module handles Cisco PIX firewall and Cisco Firewall Services
Modules (FWSM).  
Java class : **fr.univrennes1.cri.jtacl.equipments.cisco.pix.Pix**

It has been tested with Cisco PIX/FWSM of type:

- Cisco FWSM WS-SVC-FWM-1, Firewall Version 4.0(4)
- Cisco PIX-525, PIX Security Appliance Software Version 7.2(4)33.

### Configuration

The configuration of this module is made by a \<file\> XML entity
specifying at least the native configuration file of the firewall (by
example the output of a write network or a show running-config on the
firewall).

#### Firewall native configuration files

    <file filename="path/to/the/file" />

Several files can be specified, by using more than one \<file\> XML
entity. In this case the files are read one by one:

    <file filename="./file1" />
    <file filename="./file2" />

#### Routing options

See [Common routing options](/public/commonrouting).

#### Options

See [Common equipment options](/public/commonoptions).

### Features

#### Commands recognized by the module

- **interface** name \[...\] \[shutdown\]  
  Lsfw creates an interface named "name", except if the shutdown keyword
  is specified.

<!-- -->

- **nameif** name  
  Overrides the name of the interface by the new name 'name'.

<!-- -->

- **ip address** ip-address mask \[...\]  
  Affects the ip-address/mask to the interface (other keywords are
  ignored).

<!-- -->

- **access-group** access-list-id in \| out interface interface-name  
  Binds the access-list 'access-list-id' to the interface
  'interface-name', in the direction 'in' or 'out'.

<!-- -->

- **route** interface-name ip-address mask nexthop \[...\]  
  Add a route (IPv4) in the Lsfw's routing engine (other keywords are
  ignored).

<!-- -->

- **ipv6 address** ip-address \[...\]  
  Affects the ipv6 ip-address to the interface (other keywords are
  ignored).

<!-- -->

- **ipv6 route** interface-name ip-address/len nexthop \[...\]  
  Adds a route (IPv6) in the Lsfw's routing engine (other keywords are
  ignored).

<!-- -->

- **name** ip_address 'name' \[description text\]  
  Adds a name which can be used in place of an IP address in rules.

<!-- -->

- **object-group**  
  Lsfw handles the following object-groups:
- object-group network
- object-group protocol
- object-group service (and extended object-group service)
- object-group icmp-type

And the associated items:

- group-object
- service-object
- port-object
- icmp-object
- network-object

<!-- -->

- **access-list**  

<!-- -->

    access-list id [line line-number] [extended] {deny | permit}
    {protocol | object-group protocol_obj_grp_id | object group enhanced_grp_id}
    {src_ip mask | interface ifc_name | object-group network_obj_grp_id}
    [operator port | object-group service_obj_grp_id]
    {dest_ip mask | interface ifc_name | object-group network_obj_grp_id}
    [operator port | object-group service_obj_grp_id | object-group icmp_type_obj_grp_id]
    [log [[level] [interval secs] | disable | default]]
    [inactive | time-range time_range_name]

Lsfw ignores log, interval, time, tcp flags. If an ACL is marked
'inactive', Lsfw ignores it. Lsfw does not support interface name in the
source or in the destination but other specifications are supported.

### Limitations

- When probing, Lsfw only uses the access-lists bound to an interface
  with the command "access-group". Lsfw accepts several "access-group"
  commands for one interface, in both directions.

<!-- -->

- IPv6 access-lists are not implemented.

<!-- -->

- NAT is not yet implemented.

### Configuration template

<https://raw.githubusercontent.com/plamaiziere/lsfw/main/doc/config/ciscopix.xml>

### Equipment specific shell command

The Pix module recognizes the following shell commands, via the Lsfw
"equipment" command:

#### help

Displays a short help.

#### show

show name \| enhanced-service \| icmp-group \| network-group \|
protocol-group \| service-group \[(used \| unused)\] : Displays the
specified items.

If 'used' or 'unused' is specified, displays only the used or unused
items.

examples:

    show name unused
    show network-group

#### xref

See [[Cross references|Equipment-Cross-references]].
