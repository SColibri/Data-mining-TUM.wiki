# Deploy software configuration

## Create resource using OS::HEAT::SoftwareConfig

Install using bash code, the following code is an example for installing java 8:

```yaml
# dependencies installation
java_install:
    type: OS::Heat::SoftwareConfig
    properties:
        group: ungrouped
        config: |
        #!/usr/bin/bash
        sudo apt -y update
        sudo apt -y install openjdk-8-jdk openjdk-8-jre
```

## Run configurations using OS::HEAT::MultiparMime

You can use the OS::HEAT::MultiparMime for running multiple commands in one instruction set, example:

```yaml
m_server_init:
    type: OS::Heat::MultipartMime
    properties:
      parts:
      - config: {get_resource: java_install}
      - config: {get_resource: other1_install}
      - config: {get_resource: Other2_install}
```