<p align="center">
  <img src="https://github.com/SimonUzL/STARQL/blob/master/Images/cluster.png" alt="Cluster example visualization"/>
</p>
# Download 
You can download Apache Spark from this [link](http://spark.apache.org/downloads.html). Please choose the version `2.1.0` and `Pre-built for Hadoop 2.7 and later`.

Extract it and copy it to `/opt/`:
````
user@master:~$ tar -xzf spark-2.1.0-bin-hadoop2.7.tgz
user@master:~$ sudo mv spark-2.1.0-bin-hadoop2.7 /opt/
````

# Configuration
Set the correct directory permissions and switch to `/opt/spark-2.1.0-bin-hadoop2.7/conf/` with:
````
user@master:~$ sudo chown starql:cluster -R /opt/spark-2.1.0-bin-hadoop2.7/
user@master:~$ sudo su starql
starql@master:~$ cd /opt/spark-2.1.0-bin-hadoop2.7/conf/
````

Rename some files:
````
starql@master:~$ mv log4j.properties.template log4j.properties
starql@master:~$ mv spark-env.sh.template spark-env.sh
starql@master:~$ mv slaves.template slaves
starql@master:~$ mv spark-defaults.conf.template spark-defaults.conf
````
1. **log4j.properties**  
Set the line `log4j.rootCategory=INFO, console` to `log4j.rootCategory=ERROR, console` for a better usability.

2. **slaves**
When you only want to use the master node, then your `slaves` file should look like this:
````
master
````

When you want to use more than one node, then it should look like this:
````
spark00
spark01
....
````

3. **spark-env.sh**
When you just use one node and want to test starql, then the is no need to modify this file. But when you use more then on node, then you should. Assume the master node has 10 GB of Ram and the slaves have each 4 Cores with 8 GB of Ram. Then we recommend these settings:
````bash
export SPARK_EXECUTOR_CORES=3
export SPARK_EXECUTOR_MEMORY=6G
export SPARK_DRIVER_MEMORY=8G
export SPARK_MASTER_HOST=master
````

Note that you should leave at least on core and 2 GB of Ram for the OS and Hadoop.

When you work with a huge amount of data, then you can add local disks with:
````bash
export SPARK_LOCAL_DIRS=
````