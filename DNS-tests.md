# Recursive

Check My DNS - https://cmdns.dev.dns-oarc.net/

## DNS cache poisoning

https://www.grc.com/dns/dns.htm

https://www.dns-oarc.net/oarc/services/dnsentropy

```sh
$ dig +short porttest.dns-oarc.net TXT
porttest.y.x.w.v.u.t.s.r.q.p.o.n.m.l.k.j.i.h.g.f.e.d.c.b.a.pt.dns-oarc.net.
"45.76.113.31 is GREAT: 100 queries in 5.2 seconds from 100 ports with std dev 16846"

$ dig +short @<DNS Server IP> porttest.dns-oarc.net TXT
$ dig +short @127.0.0.1 porttest.dns-oarc.net TXT
```

## DNSSEC

https://www.grc.com/dns/dns.htm

https://dnssec.vs.uni-due.de

http://0skar.cz/dns/en/ -> Wildcard domains

https://rootcanary.org/test.html -> Algorithm test

http://www.dnssec-failed.org/ This website should not resolve

## [QNAME minimisation](https://tools.ietf.org/html/rfc7816)

```sh
$ dig txt qnamemintest.internet.nl +short
a.b.qnamemin-test.internet.nl.
"HOORAY - QNAME minimisation is enabled on your resolver :)!"
```

### [Sentinel KSK](https://tools.ietf.org/html/draft-ietf-dnsop-kskroll-sentinel) for DNSSEC Root Key Rollover

https://www.ksk-test.net/

http://www.bellis.me.uk/sentinel/

http://sentinel.research.icann.org/ Source Code: https://github.com/paulehoffman/sentinel-testbed

## DNS Leak test

https://www.dnsleaktest.com/

```sh
# You can use drill, kdig, dig or any other cool *dig tool
dig whoami.akamai.net +short
dig -t aaaa whoami.akamai.net +short
dig -t txt o-o.myaddr.l.google.com +short
dig resolver.dnscrypt.info +short
dig whoami.ultradns.net +short
dig whoami.fluffcomputing.com +short
dig -t txt whoami.v4.powerdns.org +short
dig -t txt whoami.v6.powerdns.org +short
# Other tests from https://www.dnswl.org/?p=330
dig -t txt whoami-ecs.v4.powerdns.org +short
dig -t txt whoami-ecs.v6.powerdns.org +short
dig -t loc latlon.v4.powerdns.org +short
dig -t txt amiblocked.dnswl.org +short
```
## DNS Rebind test

https://www.grc.com/dns/benchmark.htm and https://www.grc.com/dns/benchmark.htm

```sh
# These just reply IPs in the local network range
dig net127.rebindtest.com +short
dig net192.rebindtest.com +short
dig net172.rebindtest.com +short
dig net10.rebindtest.com +short
dig AAAA net127.rebindtest.com +short
dig AAAA net192.rebindtest.com +short
dig AAAA net172.rebindtest.com +short
dig AAAA net10.rebindtest.com +short
```

<!--
dig net4.rebindtest.com +short
dig AAAA net4.rebindtest.com +short
-->

https://github.com/taviso/rbndr and https://lock.cmpxchg8b.com/rebinder.html

```sh
# rbndr example
dig 7f000001.c0a80001.rbndr.us +short
```

https://github.com/brannondorsey/whonow#whonow-dns-server

```sh
# whonow example
dig A.127.0.0.1.1time.192.168.0.1.1time.repeat.rebind.network +short
```

http://rebind.network

## Reply Size Test

https://www.dns-oarc.net/oarc/services/replysizetest

```bash
dig rs.dns-oarc.net TXT +short
```

## Check if the server is open

http://www.openresolver.com

```bash
dig amiopen.openresolvers.org TXT +short
```

<!--
### EDNS Client-Subnet test

The first ip is that of the DNS Server, the second is the client-subnet if present.

```bash
$ dig +short TXT o-o.myaddr.l.google.com @127.0.0.1
"45.76.113.31"

$ dig +short TXT o-o.myaddr.l.google.com @8.8.8.8
"74.125.41.12"
"edns0-client-subnet **I removed my public ip**/32"

#dig with subnet support.
$dig +subnet=1.0.0.0 +short TXT o-o.myaddr.l.google.com @8.8.8.8
#todo
```
-->
# Authoritative

http://dnsviz.net/

## Reports

http://dnscheck.pingdom.com/

https://intodns.com/

http://viewdns.info/dnsreport/

https://www.dnssy.com/

https://mxtoolbox.com/dnscheck.aspx

## DNSSEC

https://dnssec-debugger.verisignlabs.com/

http://dnsviz.net/

## Propagation check

https://dnschecker.org/

https://tools.keycdn.com/dig