# How it works

## Synopsis

Lsfw does a light emulation of an IP network and runs, on this network,
some models of the network equipments.

The main component of Lsfw is the **Monitor**, it has several roles:

- receives the request from the user, and displays the result.
- handles the topology of the network
- passes the probes (which ares a kind of IP packet) to the virtual
  equipments, according to the topology.

![](/public/arch.png)

A network equipment is "connected" to the Monitor and plays the same
role as a real equipment (it does routing and fire-walling). The Monitor
and the equipment communicate via messages (ie methods calls). The
monitor passes the probe to the equipment -**in()**-, equipment should
notify the monitor if the probe is accepted or denied and then passes
-**out()**- the probe to the monitor.

![](/public/arch_router.png)

## Network

The network is described by several entities:

**NetworkEquipment** describes an equipment. Contains several interfaces
**Iface**.

**Iface** describes an interface. Contains several interface links
**IfaceLink**. One link per IP address.

**IfaceLink** describes the link between an interface and a network link
**NetworkLink**.

**NetworkLink** describes a link between several **IfaceLink**. The set
of all the **NetworkLink** describes the topology of the network.

*UML diagram of the network*  
![UML diagram of the network](/public/network-uml.png)

*Example of a network and its representation*  
![](/public/modelresau.png)

## Probe

Lsfw uses some "probes" to probe each equipment on the network. A probe
looks like an IP packet but also includes the user request and is used
to store the result of the probing. Probes are created as needed.

The following diagram explains the probing on a network: We probe from
R1 to R4. First, the monitor creates a probe \#0 to probe through R1.
This probe is sent to R2 and reach the monitor. The monitor creates a
child of this probe to probe R2. The same occurs on R2 and R4. R1 has
two routes to R4, it creates a copy of the probe \#0 to probe the route
via R3. We obtain two strings of probes which correspond to the two
paths to reach R4.

![probing](/public/sonde.png)

## Equipment

Each equipment is handled by a Java class which must extend the Java
class **NetworkEquipment**. This class handles the connection to the
"virtual" network and to the application. The easiest way to implement a
new equipment is to use the Java class **GenericEquipment**. This class
offers several services (such a routing engine, some common options,
...) and can be used as a template.

![hierachy](/public/hierachy-eqpt.png)