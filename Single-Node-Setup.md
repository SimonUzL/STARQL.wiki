# Single Node Setup
These installation instructions assume that you have a running instance of Ubuntu. 

1. **Oracle Java 8**  
At first it is important that you have java 8 installed on your machine. You can verify a java installation with `java -version`. You should get something like:

        java version "1.8.0_121"
        Java(TM) SE Runtime Environment (build 1.8.0_121-b13)
        Java HotSpot(TM) 64-Bit Server VM (build 25.121-b13, mixed mode)

    You can skip this step, when you already have Oracle Java 8 installed.

        sudo add-apt-repository ppa:webupd8team/java
        sudo apt-get update
        sudo apt-get install oracle-java8-installer

2. **Configuring SSH**  
In the single node setup your machine needs ssh access to itself. At first install openssh-server:

        sudo apt-get install -y openssh-server

    You can generate a ssh key pair with the following command:  

        ssh-keygen -t rsa -b 4096
 
    You can leave the field for the passphrase empty. Now you need to copy the public key to the list of authorized keys:

        ssh-copy-id -i ~/.ssh/id_rsa.pub localhost

    You can check this step with `ssh localhost`. You should be connected with your own machine without entering a password.

3. **PostgreSQL installation**

4. **Install Apache Spark**  
Now its time to download spark. You can do this with the following command:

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