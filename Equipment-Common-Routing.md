# Common routing options

As Lsfw does routing, each equipment module includes a built-in routing
engine. This section describes the configuration of this engine.

## Configuration

The configuration of the routing for an equipment is made in the
configuration file of the equipment and allows to add routes or
source-routes to the engine. If the equipment is able to retrieve its
routes (for example, Cisco routers have a route command in their
configuration file), the equipment will add the route automatically. But
sometimes it is useful to add a route or a source-route by hand.

### Adding a route

The \<route\> XML entity adds a new route in the routing engine.

    <route prefix="network" nexthop="nexthop-address" link="link-address" metric="number" />

**network**: the prefix of the route.  
**nexthop-address**: the IP address of the next-hop or 'null-route'.  
**link-address**: the ip address of the link to reach the next-hop. If
the next-hop is not on a directly connected network, link can be used to
specify the ip address of the interface to reach the next-hop.  
**metric**: a number to indicate the metric (not used at the moment) of
the route.  
The attributes link and metric are optional.

Example:

Adds a default route to 192.168.0.1

    <route prefix="0.0.0.0/0" nexthop="192.168.0.1" />

Same for IPv6

    <route prefix="::0/0" nexthop="XX:XX::1" />

Using a link to specify the interface to use (the interface owning the
ip address 192.68.2.254).

    <route prefix="192.168.1.1" nexthop="10.0.1.1" link="192.168.2.254" />

Add a null route for the network 192.168.1.0/24.

    <route prefix="192.168.1.0/24" nexthop="null-route" />

### Adding a source-route

The \<source-route\> XML entity adds a new source-route in the routing
engine. Source-route takes precedence over destination based routing.

    <source-route prefix="network" nexthop="nexthop-address" link="link-address" metric="number" />

**network**: the prefix of the route.  
**nexthop-address**: the IP address of the next-hop or 'null-route'.  
**link-address**: the ip address of the link to reach the next-hop. If
the next-hop is not on a directly connected network, link can be used to
specify the ip address of the interface to reach the next-hop.  
**metric**: a number to indicate the metric (not used at the moment) of
the route.  
The attributes link and metric are optional.

Example:

"Source route" the network 192.168.0.0/24

    <source-route prefix="192.168.0.0/24" nexthop="192.168.1.254" />

## Features

- Handles null routes.
- Handles IPv4 and IPv6.
- Directly connected networks are automatically routed.
- Routes can be displayed by the Lsfw built-in command "route".

## Limitations

- There is no way to remove a route.
- The routing is static.

## Configuration template

<https://subversion.renater.fr/anonscm/svn/jtacl/trunk/jtacl/doc/config/routing.xml>