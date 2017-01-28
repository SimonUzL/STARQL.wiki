# Single Node Setup
These installation instructions assume that you have a running instance of Ubuntu. At first it is important that you have java 8 installed on your machine. You can verify a java installation with `java -version`. You should get something like:

    java version "1.8.0_121"
    Java(TM) SE Runtime Environment (build 1.8.0_121-b13)
    Java HotSpot(TM) 64-Bit Server VM (build 25.121-b13, mixed mode)

You can skip the first step, when you have Oracle Java 8 installed.

1. Installing Oracle Java 8

        sudo add-apt-repository ppa:webupd8team/java
        sudo apt-get update
        sudo apt-get install oracle-java8-installer

2. 