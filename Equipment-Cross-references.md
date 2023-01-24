# Cross references

A useful feature of Lsfw is to keep track of each address or service port encountered in the configuration of an equipment, directly or indirectly.
For example, a firewall could declare an address as an object, this object could be included in a group of addresses and the group is then used in a firewall rule.
Cross-references allow to display all the place where this address is used.

Lsfw does the same for service ports, for example it is possible to display all the places where the port 22 (ssh) is used. 

# xref ip command

- xref ip \[format formatstring\|fmt formatstring\] \[host\]
  \[IpAddress\]: Outputs the cross reference of IP addresses on an
  equipment.

IpAddress specifies the IP to output. Any IP overlapping this IpAddress
are displayed. If "host" is specified, only references to host ip
addresses are displayed.

"format formatstring" allows to specify the output format by a
combinaison of letters:

- h: (hostname) outputs the hostname of IP addresses, doing a revert DNS
  request.
- p: (PTR) outputs the hostname of IP addresses, doing a DNS PTR
  request. This is faster than 'h'.
- l: (long) outputs all the line of configuration.
- s: (short) outputs only the line of configuration.

"fmt formatstring" allows to specify the output using format tags. The
formatstring should be quoted by " :

- %c context name.
- %C context comment.
- %e equipment name.
- %f filename of the context (without path).
- %F filename of the context (with path).
- %h hostname (using PTR like 'p').
- %H hostname (using DNS resolver like 'h').
- %i address ip (in short form as ::1).
- %I address ip (in long form).
- %l line short (first line of configuration).
- %L line long (all the lines of configuration).
- %N line number of the context.

Examples:

    xref ip
    xref ip format s
    xref ip format sh host 192.168.1.0/24
    xref ip fmt "%i; %h; %l" host 192.168.1.0/24

Example with a Pix equipment named "PIX":

    lsfw> equipment PIX xref ip format s

# xref service command

The command "xref service" outputs the cross-references of services on
  an equipment.

- xref service \[fmt formatstring\] \[proto (TCP\|UDP)\] \[from\|to\|other\] \[service_port\]

service_port specifies the services to output. It can be a service name or a
  range of ports using the first port and the last port of the
  range between parenthesis: (first,last). Spaces are not allowed in this
  notation.

fmt formatstring allows to specify the output using format tags. The formatstring
should be quoted by " :

-  %c context name.
-  %C context comment.
-  %e equipment name.
-  %f filename of the context (without path).
-  %F filename of the context (with path).
-  %h hostname (using PTR like 'p').
-  %H hostname (using DNS resolver like 'h').
-  %i address ip (in short form as ::1).
-  %I address ip (in long form).
-  %l line short (first line of configuration).
-  %L line long (all the lines of configuration).
-  %N line number of the context.
-  %p the protocols of this service.
-  %r port range of this service.
-  %t the type of this reference (FROM/TO/OTHER).

proto (TCP\|UDP) allows to filter on the service's protocols.

from\|to\|other allows to filter on the service's type. The service's type
  specifies where the service is used:  
    - from: as a source service  
    - to: as a destination service  
    - other: other usages.  

Examples:

Output references of the service tcp/ssh  
    xref service proto tcp ssh

output references for "source" service range 22..1024  
    xref service from (ssh,1024)


Example with a PacketFilter equipment named "PF":  
    lsfw> equipment PF xref service
