Welcome to the Unix-shell-programming-16CS33 wiki!
NAME
       ping, ping6 - send ICMP ECHO_REQUEST to network hosts

SYNOPSIS
       ping  [-aAbBdDfhLnOqrRUvV]  [-c count] [-F flowlabel] [-i interval] [-I
       interface] [-l  preload]  [-m  mark]  [-M  pmtudisc_option]  [-N  node‐
       info_option] [-w deadline] [-W timeout] [-p pattern] [-Q tos] [-s pack‐
       etsize] [-S sndbuf] [-t ttl] [-T timestamp option] [hop  ...]  destina‐
       tion

DESCRIPTION
       ping uses the ICMP protocol's mandatory ECHO_REQUEST datagram to elicit
       an ICMP ECHO_RESPONSE from a host or gateway.   ECHO_REQUEST  datagrams
       (``pings'')  have  an  IP and ICMP header, followed by a struct timeval
       and then an arbitrary number of ``pad'' bytes  used  to  fill  out  the
       packet.

       ping6  is  IPv6  version  of  ping,  and can also send Node Information
       Queries (RFC4620).  Intermediate hops may not be allowed, because  IPv6
       source routing was deprecated (RFC5095).

OPTIONS
       -l preload
              If preload is specified, ping sends that many packets not  wait‐
              ing for reply.  Only the super-user may select preload more than
              3.

       -L     Suppress loopback of multicast packets.  This flag only  applies
              if the ping destination is a multicast address.

       -m mark
              use  mark to tag the packets going out. This is useful for vari‐
              ety of reasons within the kernel such as using policy routing to
              select specific outbound processing.

       -M pmtudisc_opt
              Select  Path  MTU  Discovery  strategy.   pmtudisc_option may be
              either do (prohibit fragmentation, even  local  one),  want  (do
              PMTU  discovery, fragment locally when packet size is large), or
              dont (do not set DF flag).

       -N nodeinfo_option
              ping6 only.  Send ICMPv6  Node  Information  Queries  (RFC4620),
              instead of Echo Request.

              help   Show help for NI support.

              name   Queries for Node Names.

              ipv6   Queries  for  IPv6 Addresses. There are several IPv6 spe‐
                     cific flags.

                     ipv6-global
                            Request IPv6 global-scope addresses.

                     ipv6-sitelocal
                            Request IPv6 site-local addresses.


![screenshot from 2018-09-23 19-23-40](https://user-images.githubusercontent.com/43500317/45928767-a1632980-bf66-11e8-9d3b-ef4a43fa6f7a.png)

![screenshot from 2018-09-23 19-23-40](https://user-images.githubusercontent.com/43500317/45928767-a1632980-bf66-11e8-9d3b-ef4a43fa6f7a.png)