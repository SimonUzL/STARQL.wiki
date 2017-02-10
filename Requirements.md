<p align="center">
  <img src="https://github.com/SimonUzL/STARQL/blob/master/Images/cluster.png" alt="Cluster example visualization"/>
</p>

# Preinstallations
These installation instructions assume that you have a running instance of Ubuntu at every node. Please do this at every Node you want to use to query STARQL queries. 

1. **Oracle Java 8**  
At first it is important that you have Java 8 installed at every node. You can verify a Java installation with `java -version`. You should get something like this:

        java version "1.8.0_121"
        Java(TM) SE Runtime Environment (build 1.8.0_121-b13)
        Java HotSpot(TM) 64-Bit Server VM (build 25.121-b13, mixed mode)

    You can skip this step, when you already have Oracle Java 8 installed.

        sudo add-apt-repository ppa:webupd8team/java
        sudo apt-get update
        sudo apt-get install oracle-java8-installer

2. **Configuring SSH**  
At first install openssh-server at every node:

        sudo apt-get install -y openssh-server

    You can generate a ssh key pair with the following command:  

        ssh-keygen -t rsa -b 4096

3. **PostgreSQL installation**
To transform STARQL-Queries to SQL-Queries you need a running instance of 