At this page are the installation instructions for a Spark Cluster. This is necessary to compute STARQL Queries with Apache Spark.
<p align="center">
  <img src="https://github.com/SimonUzL/STARQL/blob/master/Images/cluster.png" alt="Cluster example visualization"/>
</p>
At the picture above you can see a example of a computer cluster which consists of several nodes. One master node and several slaves (slave00, slave01, ...). The master node is connected over ssh with the slave nodes. In the instructions are the names used as in the picture. Your nodes may have another names! You can see the names under `/etc/hosts`.

# Download 
You can download Apache Spark from this [link](http://spark.apache.org/downloads.html). Please choose the version `2.1.0` and `Pre-built for Hadoop 2.7 and later`.

Extract it and copy it to `/opt/`:
````bash
user@master:~$ tar -xzf spark-2.1.0-bin-hadoop2.7.tgz
user@master:~$ sudo mv spark-2.1.0-bin-hadoop2.7 /opt/
````

# Configuration
Set the correct directory permissions and switch to `/opt/spark-2.1.0-bin-hadoop2.7/conf/` with:
````bash
user@master:~$ sudo chown starql:cluster -R /opt/spark-2.1.0-bin-hadoop2.7/
user@master:~$ sudo su starql
starql@master:~$ cd /opt/spark-2.1.0-bin-hadoop2.7/conf/
````

Rename some files:
````bash
starql@master:~$ mv log4j.properties.template log4j.properties
starql@master:~$ mv spark-env.sh.template spark-env.sh
starql@master:~$ mv slaves.template slaves
starql@master:~$ mv spark-defaults.conf.template spark-defaults.conf
````

1. **log4j.properties**  
Set the line `log4j.rootCategory=INFO, console` to `log4j.rootCategory=ERROR, console` for a better usability.

1. **slaves**
When you only want to use the master node, then your `slaves` file should look like this:
    ````bash
    ## List of the master nodes
    master
    ````

    When you want to use more than one node, then it should look like this:
    ````bash
    ## List of the slave nodes
    slave00
    slave01
    ....
    ````

1. **spark-env.sh**
When you just use one node and want to test STARQL, then there is no need to modify this file. But when you use more then one node, then you should. Assume the master node has 10 GB of Ram and the slaves have each 4 Cores with 8 GB of Ram. Then we recommend these settings:
    ````bash
    export SPARK_EXECUTOR_CORES=3
    export SPARK_EXECUTOR_MEMORY=6G
    export SPARK_DRIVER_MEMORY=8G
    export SPARK_MASTER_HOST=master
    ````

    Note that you should leave at least one core and 2 GB of Ram for the OS and Hadoop.

    When you work with a huge amount of data, then you can add local disks with:
    ````bash
    export SPARK_LOCAL_DIRS=
    ````

1. **spark-defaults.conf**
When you work with a lot of data, then the correct partitioning is very important. There is no formula for doing it right. The correct partitioning depends on your STARQL Query, your data input and the hardware you use. When you only want to use one node and you use a small amount of data for a test, then you do not have to modify the file. But when you use more than one node and you are not sure which settings you should use, then we recommend these for a first try:

    Data size       | spark.default.parallelism | spark.sql.shuffle.partitions
    --------------- | ------------------------- | ----------------------------
    0 GB to 1 GB    | -                         | 200
    1 GB to 80 GB   | 10000                     | 3000
    80 GB to 200 GB | 10000                     | 6000

    Your `spark-defaults.conf` could look like this:
    ````bash
    spark.default.parallelism 10000
    spark.sql.shuffle.partitions 6000
    ````
If you want to use more than one node then you need to copy spark to all the slave nodes:
````bash
starql@master:~$ scp -r /opt/spark-2.1.0-bin-hadoop2.7/ slave00:/home/starql/
user@master:~$ ssh slave00
user@slave00:~$ sudo mv /home/starql/spark-2.1.0-bin-hadoop2.7/ /opt/
...
````

# Start
Switch to `/opt/spark-2.1.0-bin-hadoop2.7/`:
````bash
starql@master:~$ cd /opt/spark-2.1.0-bin-hadoop2.7/
````

Start the spark cluster with:
````bash
starql@master:~$ ./sbin/start-all.sh
````

With `jps` you should get the following, when you use only one node:
````bash
starql@master:~$ jps
15170 Jps
15011 Master
15107 Worker
...
````

When you use more than one node, then you should get this:
````bash
15170 Jps
15011 Master
...
````

**And Now?**  
Goto [[Hadoop Cluster Setup]] and continue with the next steps.