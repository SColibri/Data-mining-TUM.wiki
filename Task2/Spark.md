# General
<details>
    <summary>Supported Languages</summary>

**Supported languages**
* Python :
```
pip install pyspark
pyspark
```
```python
df = spark.read.json("logs.json")
df.where("age > 21").select("name.first").show()
```
* SQL :
```
$ docker run -it --rm apache/spark /opt/spark/bin/spark-sql

spark-sql>
```
```sql
SELECT
  name.first AS first_name,
  name.last AS last_name,
  age
FROM json.`logs.json`
  WHERE age > 21;
```
* Scala : 
```
$ docker run -it --rm apache/spark /opt/spark/bin/spark-shell

scala>
```

```scala
val df = spark.read.json("logs.json")
df.where("age > 21")
  .select("name.first").show()
```
* Java
```Java
Dataset df = spark.read().json("logs.json");
df.where("age > 21")
  .select("name.first").show();
```
* R
```R
df <- read.json(path = "logs.json")
df <- filter(df, df$age > 21)
head(select(df, df$name.first))
```
</details>

[**Spark cluster mode overview**](https://spark.apache.org/docs/latest/cluster-overview.html)

[**Launching on a cluster: Hadoop YARN**](https://spark.apache.org/docs/latest/running-on-yarn.html)


# Cluster Mode Overview
![cluster mode image](https://spark.apache.org/docs/latest/img/cluster-overview.png)

> Specifically, to run on a cluster, the SparkContext can connect to several types of cluster managers (either Spark’s own standalone cluster manager, Mesos, YARN or Kubernetes), which allocate resources across applications.

## Supported cluster managers
* [Hadoop YARN](https://spark.apache.org/docs/latest/running-on-yarn.html) Resource manager for Hadoop 2 and 3
* [Apache Mesos (Deprecated)](https://spark.apache.org/docs/latest/running-on-mesos.html) General cluster manager that can also run Hadoop MapReduce

## Application Submission [guide](https://spark.apache.org/docs/latest/submitting-applications.html)

## Monitoring [guide](https://spark.apache.org/docs/latest/monitoring.html)
Each driver program has a web UI, typically on port 4040. `http://<diver-node>:4040`

## Job Scheduling [guide](https://spark.apache.org/docs/latest/job-scheduling.html)


## Glossary
| Term | Meaning |
| ------ | ------ |
| Application | User program built on Spark. Consists of *driver program* and *executors* on the cluster   |
| Application jar | 	A jar containing the user's Spark application. In some cases users will want to create an "uber jar" containing their application along with its dependencies. The user's jar should never include Hadoop or Spark libraries, however, these will be added at runtime. |
| Driver Program | The process running the *main()* function of the application and creating the SparkContext |
| Cluster Manager | An external service for acquiring resources on the cluster (e.g. standalone manager, Mesos, YARN, Kubernetes) |
| Deploy mode | Distingquishes where the driver process runs: **cluster** mode launches the driver inside of the cluster, **clinet** mode launches the driver outside of the cluster |
| Worker node | Any node that can run application code insidet he cluster |
| Executor | A process launched for an application on a worker node that runs tasks and keeps data in memory or disk storage across them. Each application has it's own executors |
| Task | Unit of work sent to one executor |
| Job | A parallel computation of multiple tasks that gets spawned from a Spark action ( *save*, *collect* ) |
| Stage | Each Job get's divided into a smaller section of tasks |
