<p align="center">
  <img src="https://github.com/SimonUzL/STARQL/blob/master/Images/cluster.png" alt="Cluster example visualization"/>
</p>

**Install Apache Spark**  
You can download Apache Spark with the following command:

    wget http://d3kbcqa49mib13.cloudfront.net/spark-2.1.0-bin-hadoop2.7.tgz

Or you use this [link](http://spark.apache.org/downloads.html). Please choose the version `2.1.0` and `Pre-built for Hadoop 2.7 and later`.

Extract it and copy it to `/opt/`:

    tar -xzf spark-2.1.0-bin-hadoop2.7.tgz
    sudo mv spark-2.1.0-bin-hadoop2.7 /opt/

Now its time to do some configurations on spark. At first rename a file we need:

    mv /opt/spark-2.1.0-bin-hadoop2.7/conf/log4j.properties.template /opt/spark-2.1.0-bin-hadoop2.7/conf/log4j.properties

Set the line `log4j.rootCategory=INFO, console` to `log4j.rootCategory=ERROR, console` for a better usability.

You can do this with `nano`:

    sudo nano /opt/spark-2.1.0-bin-hadoop2.7/conf/log4j.properties

Just use `[Strg] + [o] + [Enter]` to save the file and `[Strg] + [x]` to exit.