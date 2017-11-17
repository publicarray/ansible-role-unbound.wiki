# Contents
 * [Notes](#notes)
 * [Unbound as a DNS resolver](#unbound-as-a-dns-resolver)
   * [DNS-over-TLS](#dns-over-tls)

# Notes

The examples assume that the [default variables](https://github.com/publicarray/ansible-role-unbound/blob/master/defaults/main.yml) are merged with the examples here. This can be done manually by copying the variables or automatically by setting `hash_behaviour = merge` in your `/ansible.conf`.

I recommend setting the common variables in a `/group_vars/all` file and in `/group_vars/<your-group name>` for your specific group variables. For more details: [Ansible best practices](http://docs.ansible.com/ansible/latest/playbooks_best_practices.html#group-and-host-variables). Another tip, you can create multiple files in `/group_vars/all` e.g. `/group_vars/all/configs` and `/group_vars/all/secrets`.

# Unbound as a DNS resolver

## DNS-over-TLS

```yml
unbound:
  server:
    username: unbound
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

/group_vars/all/configs:

```
coming soon
```
-->