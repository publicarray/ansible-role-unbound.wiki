# Recursive

Check My DNS - https://cmdns.dev.dns-oarc.net/

## DNS cache poisoning

https://www.grc.com/dns/dns.htm

https://www.dns-oarc.net/oarc/services/dnsentropy

```bash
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

### [Sentinel KSK](https://tools.ietf.org/html/draft-ietf-dnsop-kskroll-sentinel) for DNSSEC Root Key Rollover

http://www.ksk-test.net/

http://test.kskroll.dnssec.lab.nic.cl/

http://www.bellis.me.uk/sentinel/

http://sentinel.research.icann.org/ Source Code: https://github.com/paulehoffman/sentinel-testbed

## DNS Leak test

https://www.dnsleaktest.com/

```bash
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