<p align="center">
  <img src="https://github.com/SimonUzL/STARQL/blob/master/Images/cluster.png" alt="Cluster example visualization"/>
</p>

Assume you have a cluster like you can see in the picture. You have one master node which is connected to some slave nodes (Spark00, Spark01, ...) over ssh. 

# Master
Do the following steps only at the master node and also if you want to use only one node:

Add a new group and a user to avoid security issues:
````
sudo addgroup hadoop
sudo adduser --ingroup hadoop hduser
````
Download Apache Hadoop at the master node. You can use this [link](http://hadoop.apache.org/releases.html) in your browser. Please select the `2.7.3` binary.

Extract it and move it to `opt`:
````
tar -xzf hadoop-2.7.3.tar.gz
sudo mv hadoop-2.7.3 /opt/
````

Switch to the directory `/opt/`:
````
cd /opt/
````

Change the directory permissions:
````
sudo chown hduser:hadoop -R /opt/hadoop-2.7.3/
````
Login as the new hduser:
````
sudo -u hduser
````

Switch to the directory `/opt/hadoop-2.7.3/etc/hadoop/`:
````
cd /opt/hadoop-2.7.3/etc/hadoop/
````

You can use nano to modify the configuration files (Use `[Strg] + [o] + [Enter]` to save the file and `[Strg] + [x]` to exit.). Open the file `hadoop-env.sh` with `nano hadoop-env.sh` and modify the following line:
````
JAVA_HOME=/usr/lib/jvm/java-8-oracle
````

The path should point to your Java 8 installation. After it modify the file `core-site.xml`:
````xml
<configuration>
   <property>
      <name>fs.default.name</name>
      <value>hdfs://master:9000</value>
   </property>
</configuration>
````

Then modify the file `hdfs-site.xml`. You can set dfs.replication to more than 1 for a better reliability. 3 should be enough.
````xml
<configuration>
   <property>
      <name>dfs.replication</name>
      <value>3</value>
   </property>
   <property>
      <name>dfs.namenode.name.dir</name>
      <value>file:/opt/hadoop_tmp/hdfs/namenode</value>
   </property>
   <property>
      <name>dfs.datanode.data.dir</name>
      <value>file:/opt/hadoop_tmp/hdfs/datanode</value>
   </property>
</configuration>
````

If you want to use yarn too, then you have to edit the file `yarn-site.xml` with `nano yarn-site.xml`:
````xml
<configuration>
   <property>
      <name>yarn.resourcemanager.resource-tracker.address</name>
      <value>master:8025</value>
   </property>
   <property>
      <name>yarn.resourcemanager.scheduler.address</name>
      <value>master:8035</value>
   </property>
   <property>
      <name>yarn.resourcemanager.address</name>
      <value>master:8050</value>
   </property>
</configuration>
````

Rename the file `mapred-site.xml.template` to `mapred-site.xml` with the command:
````
mv mapred-site.xml.template mapred-site.xml
````

Then edit `mapred-site.xml` with `nano mapred-site.xml`:
````xml
<configuration>
   <property>
      <name>mapreduce.job.tracker</name>
      <value>master:5431</value>
   </property>
   <property>
      <name>mapred.framework.name</name>
      <value>yarn</value>
   </property>
</configuration>
````

Create a file with the command `nano masters` and edit it:
````
## Name of the master node
master
````

Create a file with the command `nano slaves` and modify it:
````
## List with names of the slave nodes
master
````
# Slaves
Do the following steps only if you want to use more than one node:

Add the names of the slaves to the `slaves` file with `nano slaves`. It should look likes this:
````
## List with names of the slave nodes
master
spark01
spark02
...
````

Use `scp` to copy the `/opt/hadoop` directory to the slave nodes, when you want to use more then one node. Repeat this command for all the slaves:
````
scp -r /opt/hadoop-2.7.3 spark00:/opt/
````

Hadoop is now correctly configured for our needs. We need to disable IPv6, because hadoop does not support it. To do it you need to add the following lines to `/etc/sysctl.conf`.
````
# disable ipv6
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
````

Now switch to `/opt/hadoop-2.7.3/` with:
````
cd /opt/hadoop-2.7.3/
````

Format the Hadoop File System with the command:
````
sudo ./bin/hadoop namenode -format
````

You can now start the Hadoop File System with:
````
./sbin/start-dfs.sh
````

Run the command `jps` to test for everything is working fine. You should get at least:

````

````