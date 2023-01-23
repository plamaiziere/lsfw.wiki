# Common equipment options

Each equipment module may support the following options.

### filters

Filters allow to skip and ignore lines matching a pattern in the native
configuration file of the equipment.

    <filter pattern="pattern" />

Pattern format documentation:
<http://download-llnw.oracle.com/javase/6/docs/api/java/util/regex/Pattern.html>

Several filters can be specified by using more than one \<filter\>
entity.

### options

Options are defined using the \<option\> XML entity:

    <option key="akey" value="avalue" />

The attribute key specifies the name of the option. The attribute value
specifies the value to set.

Two options are defined:

#### parse-only

    <option key="parse-only" value="true" />

This option specifies that the equipment module must only parse files
without doing any interpretation. Useful for testing and debugging.

#### dump-configuration

    <option key="dump-configuration" value="path-to-a-file" />

This option allows to dump each line recognized by a module to a file
specified in the attribute value.

## Configuration template

<https://subversion.renater.fr/anonscm/svn/jtacl/trunk/jtacl/doc/config/options.xml>