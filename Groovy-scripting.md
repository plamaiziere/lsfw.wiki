# Groovy scripting

Groovy is a dynamic language that seamlessly integrates with all
existing Java classes and libraries. It provides a nice (an easy) way to
run scripts within lsfw.

Groovy : <http://groovy.codehaus.org/>

\<note important\>Groovy support is work in progress !\</note\>

## lsfw's scripts

There are few scripts provided by lsfw in the /groovy directory of the
svn repository. They are mostly intented to test groovy within lsfw but
can be useful. They are not part of the lsfw's .jar file and you have to
copy them on a local directory.

<https://subversion.renater.fr/anonscm/svn/jtacl/trunk/jtacl/groovy/>

Each script has a small "usage" help, just run the script without
argument. You can read the source too.

## how to call a groovy script

A groovy script must be call by the lsfw's command "groovy" (or just
'g').

**groovy\|g path scriptname \[args\]**: Runs the specified groovy script
with the string args in argument.

path: the path to the script. scriptname: name of the script.

Example:

Runs the groovy script
[srvbyport.groovy](https://subversion.renater.fr/anonscm/svn/jtacl/trunk/jtacl/groovy/srvbyport.groovy)
in '/path/to/script' with arguments '80 110 25'

    lsfw> groovy /path/to/script srvbyport.groovy 80 110 25
    port: 80, name: http, aliases: www www-http
    port: 110, name: pop3, aliases:
    port: 25, name: smtp, aliases: mail

## how to test a groovy script

Groovy includes a console with a small editor which is useful to edit
and run script.

**groovyconsole\|gc \[args\]**: Runs the groovy console with the string
args in argument.

Example:

    lsfw> groovyconsole 80 110 25

## binding between lsfw and groovy

Before calling a script or the groovy console, lsfw populates the groovy
variable "lsfw". See the javadoc of the class "LsfwBinding".

[LsfwBinding](https://sourcesup.renater.fr/jtacl/apidocs/fr/univrennes1/cri/jtacl/shell/LsfwBinding.html)