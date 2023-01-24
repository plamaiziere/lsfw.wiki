# Cisco router module

This module handles Cisco IOS routers.  
Java class :
**fr.univrennes1.cri.jtacl.equipments.cisco.router.CiscoRouter**

It has been tested with Cisco routers of type:

- Cisco 7204VXR, IOS Version 12.4(6)T6.
- Cisco MSFC, IOS Version 12.2(33)SXH2.
- Cisco 2621, IOS C2600 Software (C2600-IS-M), Version 12.0(7)T
- Cisco 4000, IOS Version 12.0(4).
- Cisco WS-C3750E-24TD4TD, IOS Version 12.2(35)SE5
- Cisco WS-C3750G-24TS, IOS Version 12.2(25)SEE

### Configuration

The configuration of this module is made by a \<file\> XML entity
specifying at least the native configuration file of the router (by
example the output of a write network or a show running-config on the
router).

#### Router native configuration files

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

#### IOS commands recognized by the module

- **interface** something here  
  Lsfw creates an interface named "somethinghere", by removing white
  spaces between words.

(except if the command shutdown is found in the interface's
configuration.)

- **description** some text  
  "some text" is used as a comment for the interface.

<!-- -->

- **ip address** ip-address mask \[\]  
  Affects the ip-address/mask to the interface (other keywords are
  ignored).

<!-- -->

- **ip access-group** access-list-id in \| out  
  Bind the access-list 'access-list-id' to an interface, in the
  direction 'in' or 'out' and for IPv4.

<!-- -->

- **ip route** ip-address mask nexthop  
  Add a route (IPv4) in the Lsfw's routing engine. Other forms of the ip
  route command are not recognized.

<!-- -->

- **shutdown**  
  A shutdowned interface is ignored.

<!-- -->

- **ipv6 address** ip-address \[\]  
  Affects the ipv6 ip-address to the interface (other keywords are
  ignored).

<!-- -->

- **ipv6 traffic-filter** access-list-id in \| out  
  Bind the access-list 'access-list-id' to an interface, in the
  direction 'in' or 'out' and for IpV6.

<!-- -->

- **ipv6 route** ip-address/len nexthop  
  Add a route (IPv6) in the Lsfw's routing engine. Other forms of the
  ipv6 route command are not recognized.

<!-- -->

- **access-list**  
  \* **ip access-list**  
  \* **ipv6 access-list**  

Lsfw handles Cisco standard access-list (ACL), extended ACL, numbered
ACL and named ACL. In IOS, an access-list is a container containing some
access-list elements (ACE).

#### Standard access-list elements (ACE)

They are in the format :

    {deny | permit} source [source-wildcard] [log [word]]

Lsfw ignores the log option.

#### Extended access-list elements (ACE)

They are in the format:

    {deny | permit} protocol source source-wildcard
    destination destination-wildcard
    [precedence precedence]
    [tos tos]
    [time-range time-range-name]
    [fragments]
    [log [word] | log-input [word]]

Lsfw handles tcp/udp ports, icmp-type and icmp-message, tcp flags
(including 'established') and protocols. It ignores precedence, tos,
time-range, fragments, and log.

### Limitations

- When probing, Lsfw only uses the access-lists bound to an interface
  with the command "ip access-group" (for IPv4) or "ipv6 traffic-filter"
  (for IPv6). Lsfw accepts several "ip access-group" or "ipv6
  traffic-filter" commands for one interface, in both directions.

<!-- -->

- Access-list element allows address wildcard which does not describe a
  contiguous network (you cannot express the network in the cidr
  notation). Lsfw is not able to check them while probing if the probe's
  request IP address is a network. The module issues a warning in the
  configuration logger for such network while reading the configuration
  (because sometimes it's just a mistake from the administrator).

<!-- -->

- IPv6 has not been fully tested.

<!-- -->

- NAT is not yet implemented.

### Configuration template

<https://raw.githubusercontent.com/plamaiziere/lsfw/main/doc/config/ciscorouter.xml>

### Equipment specific shell command

#### help

Displays a short help.

#### xref

See [[Cross references|Equipment-Cross-references]].
