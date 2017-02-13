<p align="center">
  <img src="https://github.com/SimonUzL/STARQL/blob/master/Images/cluster.png" alt="Cluster example visualization"/>
</p>

**Install Apache Spark**  
You can download Apache Spark from this [link](http://spark.apache.org/downloads.html). Please choose the version `2.1.0` and `Pre-built for Hadoop 2.7 and later`.

Extract it and copy it to `/opt/`:
````
user@master:~$ tar -xzf spark-2.1.0-bin-hadoop2.7.tgz
user@master:~$ sudo mv spark-2.1.0-bin-hadoop2.7 /opt/
````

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

Set the line `log4j.rootCategory=INFO, console` to `log4j.rootCategory=ERROR, console` for a better usability.

You can do this with `nano`:

    sudo nano /opt/spark-2.1.0-bin-hadoop2.7/conf/log4j.properties

Just use `[Strg] + [o] + [Enter]` to save the file and `[Strg] + [x]` to exit.