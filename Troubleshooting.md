## master node not connecting to slave nodes
1. Create password protected ssh `ssh-keygen` on slave nodes and master node, give no name
2. Add to `authorized_keys` with `cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys ` on slave and master
3. from master node coppy public key to slave node `ssh-copy-id -i ~/.ssh/id_rsa.pub hadoop@hadoop-slave `. Replace `hadoop-slave` with name of slave node.

## **SSH-key has to be the same for the master node and slave nodes!**

## Working with Hadoop
To completely restart the hadoop file system:
* `stop-dfs.sh`
* `stop-all.sh`
* `hadoop namenod -format`
* `start-dfs.sh`
* `start-yarn.sh`

To check if everything is running right:
* on master-node `jps` you should see:
  * ```
  Jps
  NameNode
  SecondaryNameNode
  ResourceManager
  ```
* on slave-nodes `jps` should show:
  * ```
  DataNode
  Jps
  ```
## Job accepted but nothing happes
> `22/11/29 19:16:50 INFO Client: Application report for application_1669450072356_0003 (state: ACCEPTED)
22/11/29 19:16:51 INFO Client: Application report for application_1669450072356_0003 (state: ACCEPTED)`

The reason for this error was that the resource manager wasn't properly configured and the task was accepted but never allocated to any resources. To fix this make sure the `hadoop/etc/hadoop/yarn-site.xml` has the proper configuration:
```xml
<property>
    <name>yarn.resourcemanager.hostname</name>
    <values>master</values>
</property>
```
In the `/etc/hosts` file, the master alias is configured `<Static_IP> master`

