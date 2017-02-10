# Preinstallations
These installation instructions assume that you have a running instance of Ubuntu. Please to this at every Node you want to use.

1. **Oracle Java 8**  
At first it is important that you have java 8 installed at every node. You can verify a java installation with `java -version`. You should get something like:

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