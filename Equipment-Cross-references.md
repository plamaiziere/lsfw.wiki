# xref command

- xref ip \[format formatstring\|fmt formatstring\] \[host\]
  \[IpAddress\]: Outputs the cross reference of IP addresses on an
  equipment.

IPAddress specifies the IP to output. Any IP overlapping this IPAddress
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