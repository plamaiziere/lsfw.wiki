====== OpenBSD Packet Filter (PF) module ======

This module handles OpenBSD Packet Filter.\\
Java class : **fr.univrennes1.cri.jtacl.equipments.openbsd.PacketFilter**

It has been tested with the OpenBSD 4.7 to 5.1 Packet Filter and FreeBSD 10 to 11 Packet Filter.

==== Configuration ====

The configuration of this module is made by a XML file specifying:
  * the path to the native PF's 'pf.conf' file.
  * the declaration of the interfaces.
  * routes
  * file name mapping.
  * tables to read from file (for external tables).
  * anchors to read from file (for external anchors).

=== Interfaces declaration ===

Interfaces are defined using an <iface> XML entity, specifying:
  * the name of the interface (such as 'em0').
  * the free comment of the interface.
  * IP address and network of the interface.
  * Interface groups (optional).

  <iface name="name" comment="some text" ip="ipaddress"
        network="networkaddress" groups="group1 group2 group3" />

To add an IP address to an interface, use several <iface> entities with the same name for the interface (comment is then optional).
Example:
  <iface name="em0" comment="internal" ip="192.168.1.1" network="192.168.1.0/24" groups="group1 group2 group3" />
  <iface name="em0" ip="192.168.2.1" network="192.168.2.0/24" />

In Lsfw, the first IP defined for each internet familly (inet, inet6) is considered not been an alias. This is used by PF in the interface notation interface:0 (do not include interface aliases).

Groups are defined to allow the use of interface groups in PF.

=== PF configuration file (pf.conf) ===
The path to the PF's configuration file (aka pf.conf)
  <pfconf filename="path/to/the/pf.conf" />
  
=== Routes declaration ===
Path to a file containing some "route add" commands in the format "route add network nexthop [-blackhole]". Lines beginning with a '#' are skipped. If the option -blackhole is specified, a null route is added.

  <routes-file filename="path/to/file />
  
Routes can also be added using the [[public:commonrouting|Common routing options]].

=== File name mapping ===
As PF is able to read tables or anchors from files, file name mapping allows to translate file name from PF's environnement to file name relative to Lsfw.

== dirmap ===
The <dirmap> XML entity defines a directory wich is prepended before the file name from PF.
  <dirmap directory="path/directory" />

Example:

  <dirmap directory="./pf" />

if PF uses a file named "/etc/pf/anchor1", Lsfw prepends the dirmap "./pf" and uses the name "./pf/etc/pf/anchor1"

Several <dirmap> entities can be specified, Lsfw uses them in the order of the specification to find files.

== filemap ==

The <filemap> XML entity defines a "one to one mapping", from a PF's file name to a Lsfw's file name.
  <filemap from="file-from-pf" to="file-to-lsfw" />

If a file mapping is used for a file, dirmap entries are no used.

Example:

A PF table definition:
  table <foo> persist file "/etc/pf/foo1" file "/etc/pf/foo2"
  
We map the two PF files to "./files/tfiles1", "./files/tfile2"
  <filemap from="/etc/pf/foo1" to="./files/tfiles1" />
  <filemap from="/etc/pf/foo2" to="./files/tfiles2" />

Only one <filemap> per file can be specified.

=== Tables loading ===

Lsfw loads a table if specified in a PF table definition rule, using the files names translation see above. PF allows to load a table with the pfctl(8) tools. In Lsfw the <table> XML entity allows to load a table from file(s).

  <table> name="name-of-the-table" anchor="/anchor/path" filename="path/to/a/file" />
  
The name attribute is the name of the table. The anchor attribute specifies the full path of the anchor in the anchors hierarchy. If anchor is empty or missing, the table is defined in the root anchor. The filename attribute specifies the file to load.

Several <table> entities can be specified for one table to load several files.
The loading occurs after the parsing of the "pf.conf" and anchors, and so the values of the tables defined on parsing time can be overridden.

=== Anchors loading ====

Lsfw loads an anchor if specified by a PF load anchor rule, using the file name translation seen above. PF allows to load an anchor with the pfctl(8) tools. In Lsfw the <anchor> XML entity allows to load an anchor from a file.

  <anchor> name="/anchor/path" filename="path/to/a/file" />

The name attribute is the full name of the anchor, including its path in the anchors hierarchy. Relative paths are not allowed. The filename attribute specifies the file to load.

=== Options ===
See [[public:commonoptions|Common equipment options]].

The packet filter module does not handle the filter option.


==== Features ====

=== Rules recognized by the module ===

  * **option set skip on interface**

Lsfw ignores these interfaces.

  * **filtering rule**

"match" rules are treated as "pass" rules.

Rule actions:\\
**route-to(interface nodehost)**\\
**tag TAG**\\

Rule actions are taken only if the rule matches exactly the probe request and if the filtering is not yet done.

Filtering options:\\
**tagged TAG**\\

  * **table definition**

Supports inlined tables and tables loaded from file(s).

  * **load anchor rule**

Supported.

  * **anchor rule** 

Supported except the filtering options. "Quick" anchors are handled.

The call of several anchors using a '/*' is supported, but the PF's documentation is not very clear on this behavior.
In this case, Lsfw calls the anchors sorted by their name in alphabetical order. 

=== Address specification. ===
 
In Packet Filter there are many kinds of address specifications.

== interface addresses. ==
  * ifname   
  * ifname:0
  * ifname:broadcast
  * ifname:network
  
Supported.\\

  * ifname:peer
 
Not supported.
  
== dynamic interface addresses. ==
  
Supported as the non-dynamic case (except :peer).

== no-route. ==

Supported.

== urpf-failed. ==

Supported.

== route label. ==

Not supported.

== hostname resolution. ==

Supported, the "no-aliases" variant too (hostname:0)

== addresses range. ==

Supported.

== table ==

Supported.

== self ==

Supported

=== Interface specification. ===

Lsfw accepts unknown interface in interfaces lists (such as "set skip on { lo0 }") but throws an error if an unknown interface is used in an address specification (such as "lo0:broadcast").  

Lsfw handles interface groups via the groups attribute in the <iface> XML entity.

==== Limitations ====

  * IPv6 has not been tested.

  * NAT is not yet implemented.

==== Configuration template ====

[[https://subversion.renater.fr/anonscm/svn/jtacl/trunk/jtacl/doc/config/packetfilter.xml]]

==== Equipment specific shell command ====

=== help ===

Displays a short help.

=== xref ===

See [[public:xrefip|xref command]].