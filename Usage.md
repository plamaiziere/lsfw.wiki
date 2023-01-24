# User manual - uses

This section describes the uses of Lsfw. Lsfw uses a built-in shell to
interact with the user.

## built-in commands

### define

    define | d [name = value] : Defines a variable which can be used as a macro.

Without parameter, 'define' displays all the current defined variables.
define name = value allows to define a new variable named 'name' with
the value 'value' Variables can be used as a macro on the command line
preceded by a '\$'.

Variables can be defined in the main lsfw configuration file using the
\<define\> XML entity:

    <define name="name" value="value" />

The 'DFLTEQUIPMENT' variable, if defined, is used as the default
equipment specification in the probe command for IPv4. The
'DFLTEQUIPMENT6' variable, if defined, is used as the default equipment
specification in the probe command for IPv6 (see probe command).

#### Example

    lsfw> define EXTERN = equipment|interface
    lsfw> define
    EXTERN=equipment|interface
    lsfw> p on $EXTERN 1.2.3.4 192.168.0.1

Or to define the variable for each session, use a \<define\> entity in
the main Lsfw configuration file:

    <define name="EXTERN" value="equipment|interface" />

### equipment

    equipment | eq equipment-name command : Runs a command on the specified equipment.

The equipment command allows to runs a specific command on one
equipment. The commands allowed depend on the type of the equipment.

#### Example

Output the names of a Pix equipment named "pixfw" :

    equipment pixfw show names

### equipment xref ip

see [[Cross references|Equipment-Cross-references]]

### exit

    exit | e : Exits Lsfw. Same as 'quit'.

### help

    help [topic] : Displays a short help about the specified topic.

### option

    option | o [option-name = value] : Displays or sets Lsfw options.

Without parameter, 'option' displays the current value of each option.

Lsfw defines six options.

- option config.level:

The level of the logger used while reading configuration or parsing
files.

- option debug.level:

The level of the debugging logger.

- option dns.cache.ttl:

The time-to-live value (in ms) of an entry in the lsfw's DNS cache.

- option notify.level:

The level of the notify logger used when using the application.

Possible values for logger option are (from less to high):

     ALL, FINEST, FINER, FINE, CONFIG, INFO, WARNING, SEVERE, OFF.

- option maxhop:

The maximum number of probing. This number is decremented each time a
probing is done. If this number reaches 0, the probing is aborted with
an error. This option can be useful to abort a probing loop. If set to
'-1' there is no limit.

- option autoreload:

If set to true, Lsfw auto-reloads the configuration of the equipments if
a change is detected in a configuration file.

Options can be specified on the Lsfw command line using the switch
"--option option-name=value".

Example:

    $ lsfw --option debug.level=ALL --option config.level=ALL

### probe, probe6

    probe|probe6 [ProbeOptions] source destination
    [tcp | udp [portsource:][portdest] [flags tcpflags [tcpflags]] |
    [icmp [icmptype]] |
    [icmp6 [icmp6type]] |
    [protocol]

The probe command probes the network from a source IP address to a
destination IP address. Optionally, the protocol and dependent options
can be specified.

#### ProbeOptions

Several options can be specified for the probe:

- active : display active access lists.  
  \* expect expected-result: specify the expected result of the
  probing.  
  \* learn : display a short summary of the result of the probing.  
  \* no-action \| na : do not make any probe transformation or action
  while probing.  
- match : display matching access lists. This is the default.  
  \* on equipment-spec : specification of the equipment to start the
  probing.  
  \* quick-deny \| qd : stop the probing if the probe is certainly
  denied.  
  \* verbose : verbose reports.  

##### expect expected-result

The keyword "expect" specifies the expected result of the probe command.
The expected result can be one of the following values:

- routed  
  True if all the probes reach their destination address (or a border
  link).

<!-- -->

- none-routed  
  True if all the probes don't reach their destination address.

<!-- -->

- accept  
  True if all the probes are accepted by filtering rule, implies
  "routed".

<!-- -->

- deny  
  True if all the probes are denied by filtering rule, implies "routed".

<!-- -->

- may  
  True if some probes are not routed to their destination, or if some
  filtering rules are ambiguous.

The test can be negated by using a '!' before the expected result (ex:
!routed).

Lsfw does not output the complete result of the probe but just \[OK\] if
the result is the one expected, or \[FAILED\] otherwise.  
Lsfw returns 0 if all the tests are successful, 1 otherwise. This allows
to run automated test-cases.  
Example:

    A file "routing-test" containing some tests:
    probe expect routed 192.168.0.1 192.168.1.1
    probe expect routed 192.168.2.1 192.168.3.1
    probe expect routed 192.168.4.1 192.168.5.1
    probe expect deny 1.2.3.4 192.168.1.1 tcp ssh

    Run the tests:
    $ lsfw -f lsfw.xml -i routing-test
    probe expect routed 192.168.0.1 192.168.1.1 [OK]
    probe expect routed 192.168.2.1 192.168.3.1 [FAILED]
    probe expect routed 192.168.4.1 192.168.5.1 [OK]
    probe expect deny 1.2.3.4 192.168.1.1 tcp ssh [FAILED]

##### on equipment-spec

The 'on' keyword allows to specify one interface on a network equipment
where the probe will be injected. The equipment specification specifies
the name of the equipment, optionally followed by a '\|' and the name of
an interface or an IP address:

    equipments-spec: auto | autolink | equipment['|'(interface-name | ip address)]

If only the equipment is specified, lsfw tries to find a link on this
equipment.

If an interface name is specified, lsfw uses the first link available on
this interface, regardless of the source IP address of the probe (a link
describes one network connected to an interface).

The special interface name "loopback" can be use to inject a probe in an
equipment, as if the probe is sent by the equipment itself.

If an IP address is specified, lsfw uses this IP address to find the
link, regardless of the source IP address of the probe.

If the DFLTEQUIPMENT variable is defined, lsfw uses this variable as a
default equipment specification when no candidate link is found for IPv4
addresses.

If the DFLTEQUIPMENT6 variable is defined, lsfw uses this variable as a
default equipment specification when no candidate link is found for IPv6
addresses.

If the keyword "auto" is specified, lsfw tries to find and equipment
which has the source ip address on one of its interfaces, and then
injects the probe on the loopback interface of the equipment. If no
equipment is found, lsfw reverts to "autolink".

If the keyword "autolink" is specified, lsfw uses the destination ip
address and the routing tables of the equipments to select the equipment
where the probe should be injected.

##### no-action

If no-action is set, an equipment must not do any action on the probe
like transformation or routing.

#### Addresses

Source and destination addresses can be a hostname, an IP address or a
network. If a hostname is specified, it is resolved using DNS. The probe
command uses IPv4 resolution and the probe6 command uses IPv6
resolution.

By default, Lsfw tries to find a network equipment where the probe will
be injected using the source IP address of the probe. If there is zero
or more than one candidate, Lsfw rejects the command with an error.

The "=host/mask" notation in the source address of the probe specifies
to use the host address (instead the network address) when looking for
the equipment where the probe will be injected.

#### Protocol

The protocol is specified using a number or the name of the protocol.
Names are resolved using an internal database.

##### udp/tcp

If the protocol is udp or tcp, port source and port destination can be
specified using the form \[portsource:\]\[portdest\]

Port can be a range, a number, the name of a service or one of the
keywords "any, none, known, reg, dyn". Services are resolved using an
internal services database.

The following keywords can be used instead of a service name:

- none : a "none" port which never match.
- any : an "any" port which always match. This is the default.
- known: a "well known" port between 0..1023.
- reg : a "registered" port between 1024..49151.
- dyn : a "dynamic" port between 49152..65535.

A range of ports can be specified using the first port and the last port
of the range between parenthesis: (first,last). Spaces are not allowed
in this notation.

##### tcp flags

If the protocol is tcp, several tcp flags can be specified using the
form flags tcpflags \[tcpflags\]. If several tcpflags are specified, the
probe matches if at least one tcpflags matches.

tcpFlags can be a combinaison of flags, the keyword 'any' or the keyword
'none'. 'none' designates a tcpflags with all flags unset. 'any' matches
all tcpflags, and is the default when flags are unspecified.

A TCP flag is specified using a letter in uppercase or lowercase. A flag
in uppercase specifies that the flag is set, in lowercase the flag is
unset.

TCP flags:

- W: CWR
- E: ECE
- U: URG
- A: ACK
- P: PSH
- R: RST
- S: SYN
- F: FIN

##### icmp/icmp6

If the protocol is icmp or icmp6, the icmp-type or the icmp message can
be specified.

Icmp-type/icmp6-type can be a number or the name of an icmp-type or an
icmp message. Names are resolved using an internal database.

#### Examples

    Probe from 192.168.1.2 to google, no protocol specification
    lsfw> probe 192.168.1.2 www.google.com

    Probe from the network 192.168.1.2/24 to google, no protocol specification
    lsfw> probe 192.168.1.2/24 www.google.com

    Same for tcp and http for the destination port.
    lsfw> probe 192.168.1.2/24 www.google.com tcp http

    Port source http
    lsfw> probe 192.168.1.2/24 www.google.com tcp http:

    Port source and port dest
    lsfw> probe 192.168.1.2/24 www.google.com tcp 1024:http

    Port source and port dest, using a dynamic port for the source port
    and a destination port between 80 and 443.
    lsfw> probe 192.168.1.2/24 www.google.com tcp dyn:(http,https)

    Icmp echo
    lsfw> probe 192.168.1.2/24 1.2.3.4 icmp echo

    Probe from the equipment "router1", interface 'if0' using an equipment specification
    lsfw> probe on router1|if0 192.168.1.2/24 1.2.3.4 icmp echo

    Using expect in test mode
    $ echo probe expect deny 1.2.3.4 192.168.1.2 tcp ssh | lsfw -f lsfw.xml -t 

    Probe from "www.afnic.fr" (IpV4), applying a netmask.
    lsfw> probe www.afnic.fr/16 1.2.3.4

    Probe from "www.afnic.fr" (IpV6), applying a netmask.
    lsfw> probe6 www.afnic.fr/16 ::1

    Probe from 192.168.1.2/24, but use the host address 192.168.1.2 to find the equipment
    where the probe should be injected (instead using the network 192.168.1.0/24).
    lsfw> probe =192.168.1.2/24 1.2.3.4

    Probe with tcp flag SYN set.
    lsfw> probe 192.168.1.2/24 www.google.com tcp flags S

    Probe with tcp flags SYN set and ACK unset (a TCP connection).
    lsfw> probe 192.168.1.2/24 www.google.com tcp http flags Sa

### quit

    quit | q : Exits Lsfw. Same as 'exit'.

### reload

    reload [equipment-name] : reloads the configuration.

Without parameter, the reload command reloads all the configuration of
Lsfw.  
If an equipment-name is specified, Lsfw reloads the configuration of
this equipment. The topology is also reloaded and rebuilt.

#### Example

    lsfw> reload
    lsfw> reload router1

### route

    route [equipment] : Displays the routes.

Without parameter, the route command displays the routes of all
equipments. If an equipment is specified, displays the routes of this
equipment only.

The format of the output depends on the equipment and may change.

#### Example

    lsfw> route R1
    Routes on R1
    -------------------
    IPv4 routes
    10.0.0.0/24   10.0.0.0/24 0   eth0 - 10.0.0.1 - 10.0.0.0/24
    10.0.1.0/24   10.0.1.0/24 0   eth1 - 10.0.1.1 - 10.0.1.0/24

    IPv6 routes
    (none)

### topology

    topology | t [connected | !connected] [equipment | IP-address] 
        : Displays the topology of the network.  

- connected : displays connected networks.
- !connected : displays non-connected networks (leaf networks connected
  to only one equipment).
- equipment : name of the equipment to display.
- Ip-Address : IP address or network. Displays only networks matching
  this address.

In Lsfw, the topology is described by some objects named 'network
links', connecting network interfaces to each other by a 'network'. A
network link contains the IP address of the network (such as
192.168.0.0/16) and a list of links to the interfaces connected via this
network link. A network link is 'connected' if it has more than one link
to an interface, otherwise, it describes a leaf network.

#### Example

Two routers, R1 and R2. R1 has a network 10.0.0.0/24 and is connected
via the network 10.0.1.0/24 to R2. The first line displays the topology
of the network 10.0.0.0/24. It is connected to R1, interface eth0, IP
address 10.0.0.1. The second line displays the topology of the network
10.0.1.0/24. It is connected to R1 and R2.

    lsfw> topology
    10.0.0.0/24 {R1(eth0 - 10.0.0.1)}
    10.0.1.0/24 {R2(eth0 - 10.0.1.2), R1(eth1 - 10.0.1.1)}

    lsfw> topology R1
    10.0.0.0/24 {R1(eth0 - 10.0.0.1)}
    10.0.1.0/24 {R2(eth0 - 10.0.1.2), R1(eth1 - 10.0.1.1)}

    lsfw> t !connected
    10.0.0.0/24 {R1(eth0 - 10.0.0.1)}

    lsfw> t connected
    10.0.1.0/24 {R2(eth0 - 10.0.1.2), R1(eth1 - 10.0.1.1)}

    lsfw> t 10.0.0.5
    10.0.0.0/24 {R1(eth0 - 10.0.0.1)}

    lsfw> t 10.0.0.0/23
    10.0.0.0/24 {R1(eth0 - 10.0.0.1)}
    10.0.1.0/24 {R2(eth0 - 10.0.1.2), R1(eth1 - 10.0.1.1)}

## Lsfw command line options

The following switches are available on the command line.

- -c, --command \<command to execute\>

Executes the command in argument and quit.

- -f, --file \<configuration file\>

Uses the configuration file in argument.

- -h, --help

Displays a short help.

- -i, --input \<input file\>

Reads and executes the commands from the input file in argument and
quit.

- -n, --no-interactive

Non interactive mode. In this mode, Lsfw does not output the prompt
"lsfw\>".

- -o, --option \<option to set (option=value)\>

Sets the option in argument with the specified value. See the built-in
command option.

## Probing and result

A probing is done by injecting a probe on the interface of a network
equipment. The equipment takes the probe, filters it in input, routes
it, filters it on output and then sends new probes (one per route) on
the output to probe the next equipments.

So, a probing is a list of probes following some paths. Lsfw maintains
three lists of probing.

- **Routed probes**: probes which reach their destination. Routed probes
- **Killed probe**: probes which do not reach their destination, because
  of the routing (no route or time-to-live expiration).
- **Looping probe**: probes which do not reach their destination,
  because there is a loop in the path of the probe.

Lsfw displays the result of the probing in the order above.

For each probing, Lsfw displays the path followed by the probes with:

- the name and the comment of the equipment.
- the name and the comment of the incoming interface.
- the IP address and the network address of the incoming interface.
- the name and the comment of the outgoing interface.
- the IP address and the network address of the outgoing interface.
- the IP address of the next-hop.

Example:

    Path: 
    On: equipment (comment) 
        incoming interface (comment)
            interface IP: "interface's IP address" network: "interface's network" 
        outgoing interface (comment)
            interface IP: "interface's IP address" network: "interface's network"
            nexthop: "nexthop's IP address"

Then Lsfw displays the access-lists matching the request of the probe
command in the order of the path, equipment by equipment. Each matching
access-lists is displayed with the indication of the file name and the
line number where the access-list is declared. Depending on the
equipment, the access-list can display other elements. For example,
Cisco router displays the name of the access-list between \[\]. Packet
Filter displays the anchor of the rule.

Access-list has an action ACCEPT, DENY or MAY.

- ACCEPT: the ACL accepts the packet.
- DENY: the ACL denies the packet.
- MAY: Undetermined result (we don't know).

In verbose mode or if the probe option "active" is specified, Lsfw also
displays the active ACL. The active ACL is the access-list accepting or
denying the packet, according to the logic of the packet filter used by
the equipment (Cisco equipments use a "first match" logic, Packet Filter
uses a "last match" logic).

## IP Addresses

You can specify an IP address using a hostname prepended by the
character '@' or '@@'. A single '@' asks for IPv4 name resolution and
two '@' ask for IPv6 name resolution.

For example : @localhost is the same as 127.0.0.1 (IPv4).

@localhost/24 is the same as 127.0.0.1/24 (IPv4).

@@localhost is the same as ::1 (IPv6)
