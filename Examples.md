# Contents
 * [Notes](#notes)
 * [Unbound as an open DNS resolver](#unbound-as-an-open-dns-resolver)
   * [DNS-over-TLS](#dns-over-tls)
 * [Unbound as a local DNS cache](#unbound-as-a-local-dns-cache)

# Notes

The examples assume that the [default variables](https://github.com/publicarray/ansible-role-unbound/blob/master/defaults/main.yml) are merged with the examples here. This can be done manually by copying the variables or automatically by setting `hash_behaviour = merge` in your `/ansible.conf`.

I recommend setting the common variables in a `/group_vars/all` file and in `/group_vars/<your-group name>` for your specific group variables. For more details: [Ansible best practices](http://docs.ansible.com/ansible/latest/playbooks_best_practices.html#group-and-host-variables). Another tip, you can create multiple files in `/group_vars/all` e.g. `/group_vars/all/configs` and `/group_vars/all/secrets`.

# Unbound as an open DNS resolver

## DNS-over-TLS

```yml
unbound:
  server:
    # listen on all interfaces on port 853, answer queries from the local subnet.
    interface: [0.0.0.0@853, '::0@853']
    access-control: 0.0.0.0/0 allow # This is for an open resolver. Change to your needs.
    ssl_service_key: "private.key"
    ssl_service_pem: "certificate.pem"
    ssl_port: 853
    incoming_num_tcp: 100 # Number of simultaneous incoming TCP connections per thread to allow
    # Listen on UDP but still issues queries upstream over UDP.
    # Only available in 1.6.7 and later
    udp_upstream_without_downstream: yes
    qname_minimisation: yes # Enable QNAME minimisation to increase client privacy
    hide_identity: yes
    hide_version: yes
    hide_trustanchor: yes # only available in 1.6.2 and later
    so_reuseport: yes # check that your kernel has support
```

Refer to https://dnsprivacy.org/wiki/display/DP/Using+Unbound+as+a+DNS+Privacy+server for more information

<!--
## DNSCrypt


```
coming soon
```
-->

# Unbound as a local DNS cache

```yml
unbound:
  server:
    interface: 127.0.0.1
    cache_max_ttl: 86400 # 14400=4h 86400=1day (default)
    cache_min_ttl: 600 # 86400=1day 43200=12h 3600=1h 1800=30m 1200=20m 900=15m 600=10m 300=5m=standard, 0 (default)
    cache_max_negative-ttl: 3600 # 1h (default)
    # serve_expired: yes 
    prefetch: yes
    prefetch_key: yes
    forward_zone:  # https://gist.github.com/roge-/e7d926a3b3551a0f3769 https://gist.github.com/kometchtech/8c1b91ec427b264fbe97
      name: "."                 # https://public-dns.info/
      forward_addr:
        - 9.9.9.9               # Quad9(https://www.quad9.net/) - blocklist
        - 2620:fe::fe           # Quad9(https://www.quad9.net/) - blocklist
        - 9.9.9.10              # Quad9(https://www.quad9.net/) - no blocklist
        - 2620:fe::10           # Quad9(https://www.quad9.net/) - no blocklist
        - 8.8.4.4               # Google(https://developers.google.com/speed/public-dns/)
        - 8.8.8.8               # Google(https://developers.google.com/speed/public-dns/)
        - 2001:4860:4860::8888  # Google(https://developers.google.com/speed/public-dns/)
        - 2001:4860:4860::8844  # Google(https://developers.google.com/speed/public-dns/)
        - 208.67.222.220        # OpenDNS(https://www.opendns.com/ https://umbrella.cisco.com/)
        - 208.67.222.222        # OpenDNS(https://www.opendns.com/ https://umbrella.cisco.com/)
        - 185.121.177.177       # OpenNIC(https://www.opennic.org/)
        - 64.6.64.6             # Verisign(https://www.verisign.com/en_US/security-services/public-dns/index.xhtml)
        - 64.6.65.6             # Verisign(https://www.verisign.com/en_US/security-services/public-dns/index.xhtml)
        - 37.235.1.174          # FreeDNS(https://freedns.zone/)
        - 37.235.1.177          # FreeDNS(https://freedns.zone/)
        - 84.200.69.80          # DNS Watch(https://dns.watch/index)
        - 84.200.70.40          # DNS Watch(https://dns.watch/index)
        - 2001:1608:10:25::1c04:b12f  # DNS Watch(https://dns.watch/index)
        - 2001:1608:10:25::9249:d69   # DNS Watch(https://dns.watch/index)
        - 91.239.100.100        # UncensoredDNS(https://blog.uncensoreddns.org/)
        - '2001:67c:28a4::'     # UncensoredDNS(https://blog.uncensoreddns.org/)
```