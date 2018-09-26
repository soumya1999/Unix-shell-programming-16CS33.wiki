Welcome to the Unix-shell-programming-16CS33 wiki!
# Command:ping6
OPTIONS:
# 1)-l option:

  -l preload

  Description:If preload is specified, ping sends that many packets not  wait‐
  ing for reply.  Only the super-user may select preload more than 3.

  Output:
![screenshot 6 2](https://user-images.githubusercontent.com/43500317/46099254-ea73e180-c1e3-11e8-89d9-6eb09aa4d3e2.png)


# 2)-L option:

  -L    
 
  Description:Suppress loopback of multicast packets.  This flag only  applies
  if the ping destination is a multicast address.

  Output:![screenshot 7 2](https://user-images.githubusercontent.com/43500317/46099291-05deec80-c1e4-11e8-8b36-81c1bea32b30.png)


# 3)-m option:

  -m mark

  Description: use  mark to tag the packets going out. This is useful for vari‐
  ety of reasons within the kernel such as using policy routing to
  select specific outbound processing.

  Output:![screenshot 3 2](https://user-images.githubusercontent.com/43500317/46099079-7c2f1f00-c1e3-11e8-8000-6208f8b01f44.png)


# 4)-M option:

  -M pmtudisc_opt

   Description:Select  Path  MTU  Discovery  strategy.   pmtudisc_option may be
   either do (prohibit fragmentation, even  local  one),  want  (do
   PMTU  discovery, fragment locally when packet size is large), or
   dont (do not set DF flag).

   Output:![screenshot 3 3](https://user-images.githubusercontent.com/43500317/46099143-a680dc80-c1e3-11e8-8d5d-e04aec83dd01.png)



# 5)-N option:

  -N nodeinfo_option

   Description:ping6 only.  Send ICMPv6  Node  Information  Queries  (RFC4620),
              instead of Echo Request.

              help   Show help for NI support.

              name   Queries for Node Names.

              ipv6   Queries  for  IPv6 Addresses. There are several IPv6 spe‐
                     cific flags.

                     ipv6-global
                            Request IPv6 global-scope addresses.

                     ipv6-sitelocal
                            Request IPv6 site-local addresses.
  Output:![screenshot 4 2](https://user-images.githubusercontent.com/43500317/46099185-c912f580-c1e3-11e8-8aa7-61c762e3de45.png)




