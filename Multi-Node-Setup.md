<p align="center">
  <img src="https://github.com/SimonUzL/STARQL/blob/master/Images/cluster.png" alt="Cluster example visualization"/>
</p>

Please use at first the guide for a single node setup. 

1. **Install and set up Apache Hadoop**
    Now we need the Hadoop File System (hdfs). At first download it:

        wget http://ftp.halifax.rwth-aachen.de/apache/hadoop/common/hadoop-2.7.3/hadoop-2.7.3.tar.gz

    Alternatively you can use this [link](http://hadoop.apache.org/releases.html) in your browser. Please select the `2.7.3` binary.

    After that extract it and move it to `opt`:

        tar -xzf hadoop-2.7.3.tar.gz
        sudo mv hadoop-2.7.3 /opt/
