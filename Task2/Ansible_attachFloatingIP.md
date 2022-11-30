# Ansible attach floating IP

## Floating Point section

For ease of use we first add a parameter list in our file and add the network variable:

```yaml
parameters:
  network:
    type: string
    default: MWN
```

### Create floating IP
To create a floating IP we use the command:

```yaml
  floating_ip:
    type: OS::Neutron::FloatingIP
    properties:
      floating_network: { list_join: ['', [{ get_param: network }, '_pool']] }
```

### Associate the floating point
The following code associates the floating IP

```yaml
  floating_ip_association:
    type: OS::Neutron::FloatingIPAssociation
    depends_on:
      - server
      - floating_ip
    properties:
      floatingip_id: { get_resource: floating_ip }
      port_id: { get_attr: [server, addresses, { get_param: network }, 0, port] }
```

## Also read
- [How to create a instance](Ansible_createInstance.md)