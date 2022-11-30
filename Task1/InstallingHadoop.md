### Installing Hadoop filesystem
A complete tutorial for setting up a cluster with three nodes can be found [here!](https://www.linode.com/docs/guides/how-to-install-and-set-up-hadoop-cluster/).

To install hadoop on the master node on the master node we run the following commands:

```bash
wget http://apache.cs.utah.edu/hadoop/common/current/hadoop-3.3.4.tar.gz
tar -xzf hadoop-3.3.4.tar.gz
mv hadoop-3.3.4 hadoop
```

#### Warning: installation can take some time
![hadoop](Installing_hadoop.png)

### Add hadoop to PATH
Add hadoop to PATH in .bashrc file by adding the following commands:

```bash
# Add hadoop to PATH
export HADOOP_HOME=${HOME}/hadoop
export PATH=${PATH}:${HADOOP_HOME}/bin:${HADOOP_HOME}/sbin
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
```