# Create instance

To create a new instance it is necessary to manually create a volume beforehand and after creating the volume we can then create a new instance:

## Create Heat file .yml
Here we use the example from [lrz](https://doku.lrz.de/display/PUBLIC/Heat+Orchestration) and take it apart

#### Header
The header of the file should always define the template version

```yaml
heat_template_version: queens
description: Launch a server
```

#### Create new volume
Here we create a new volume using an ubuntu image

```yaml
resources:
  volume:
    type: OS::Cinder::Volume
    properties:
      name: Master_Volume # Name of volume
      image: Ubuntu-20.04-LTS-focal # Image name
      size: 20 # Volume size
```

#### Create new instance
Now we create a new instancce as follows

```yaml
  server:
    type: OS::Nova::Server
    depends_on: volume
    properties:
      name: master_node # Instance name
      flavor: lrz.small # Instance size
      key_name: UbuntuKey # ssh key name
      block_device_mapping_v2:
        - volume_id: { get_resource: volume } # refers to the previous created volume
      networks:
        - network: MWN # network type we can also use internet
```

#### Use yaml variables for defining parameters
You can set variables in yaml as follows (more bout yaml [data types](https://www.javatpoint.com/yaml-data-types)):

```yaml
parameters: # set parameter list
  var_name: # Variable name (set any name here)
    type: string # Variable data type 
    default: myserver # value, if default valuse is not set, the webUI will prompt the user for it
```

and for calling a parameter you would set it with:

```yaml
    property_to_set: { get_param: var_name }
```

## Also read
- [How to attach a floating number](Ansible_attachFloatingIP.md)