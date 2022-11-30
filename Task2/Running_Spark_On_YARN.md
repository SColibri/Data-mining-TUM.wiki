# Overview of guides
# [Official documetnation](https://spark.apache.org/docs/latest/running-on-yarn.html)
# [Spark Installation on Ubuntu](https://sparkbyexamples.com/spark/spark-installation-on-linux-ubuntu/)
# [Spark setup on Yarn Cluster](https://sparkbyexamples.com/spark/spark-setup-on-hadoop-yarn/)

## Preqrequisites:
- [ ] Install Hadoop
- [ ] Install Yarn

### Configure yarn
On `yarn-site.xml` file, configure default node manager memory, yarn scheduler minimum, and maximum memory configurations.
<details>

```xml
<property>
    <name>yarn.nodemanager.resource.memory-mb</name>
    <value>1536</value>
</property>
<property>
    <name>yarn.scheduler.maximum-allocation-mb</name>
    <value>1536</value>
</property>
<property>
    <name>yarn.scheduler.minimum-allocation-mb</name>
    <value>128</value>
</property>
<property>
    <name>yarn.nodemanager.vmem-check-enabled</name>
    <value>false</value>
</property>
```
</details>

Configure `mapred-site.xml` file
<details>

```xml
<property>
	<name>yarn.app.mapreduce.am.resource.mb</name>
	<value>512</value>
</property>
<property>
	<name>mapreduce.map.memory.mb</name>
	<value>256</value>
</property>
<property>
	<name>mapreduce.reduce.memory.mb</name>
	<value>256</value>
</property>
<property>
	<name>yarn.app.mapreduce.am.env</name>
	<value>HADOOP_MAPRED_HOME=$HADOOP_MAPRED_HOME</value>
</property>
<property>
	<name>mapreduce.map.env</name>
	<value>HADOOP_MAPRED_HOME=$HADOOP_MAPRED_HOME</value>
</property>
<property>
	<name>mapreduce.reduce.env</name>
	<value>HADOOP_MAPRED_HOME=$HADOOP_MAPRED_HOME</value>
</property>
```
</details>

### Install Spark
>**Note:** Using [this tutorial](https://sparkbyexamples.com/spark/spark-setup-on-hadoop-yarn/)

Running Spark on YARN requires a binary distribution of Spark, which can be downloaded [here](https://spark.apache.org/downloads.html)

Or run these commands:
```bash
# Download Apache spark latest Version
wget http://apache.claz.org/spark/spark-2.4.0/spark-2.4.0-bin-hadoop2.7.tgz

#Unzip files and rename to spark
tar -xzf spark-2.4.0-bin-hadoop2.7.tgz
mv spark-2.4.0-bin-hadoop2.7 spark

#Add spark environment variables to .bashrc or .profile file
vi ~/.bashrc

export HADOOP_CONF_DIR=$HADOOP_HOME/etc/hadoop
export SPARK_HOME=/home/ubuntu/spark
export PATH=$PATH:$SPARK_HOME/bin
export LD_LIBRARY_PATH=$HADOOP_HOME/lib/native:$LD_LIBRARY_PATH

#load env variables to the opened session by running following command
source ~/.bashrc

#Edit $SPARK_HOME/conf/spark-defaults.conf and set spark.master to yarn
spark.master yarn
spark.driver.memory 512m
spark.yarn.am.memory 512m
spark.executor.memory 512m

```
To test the installation you can run the sample spark job:
```bash
spark-submit --deploy-mode client --class org.apache.spark.examples.SparkPi $SPARK_HOME/examples/jars/spark-examples_2.12-3.3.1.jar 10
```

## Launching Spark on YARN
To launch a Spark application in cluster mode:

```
$ ./bin/spark-submit --class path.to.your.Class --master yarn --deploy-mode cluster [options] <app jar> [app options]
```

<details>
    <summary>Example</summary>

```bash
$ ./bin/spark-submit --class org.apache.spark.examples.SparkPi \
--master yarn \
--deploy-mode cluster \
--driver-memory 4g \
--executor-memory 2g \
--executor-cores 1 \
--queue thequeue \
examples/jars/spark-examples*.jar \
10
```

</details>

To launch a Spark application in **client** mode replace `--deploy-mode cluster ` with `--deploy-mode client` and vice versa

## Adding Other JARs
> In cluster mode, the driver runs on a different machine than the client, so SparkContext.addJar won’t work out of the box with files that are local to the client. To make files on the client available to SparkContext.addJar, include them with the --jars option in the launch command.

```bash
$ ./bin/spark-submit --class my.main.Class \
    --master yarn \
    --deploy-mode cluster \
    --jars my-other-jar.jar,my-other-other-jar.jar \
    my-main-jar.jar \
    app_arg1 app_arg2
```

