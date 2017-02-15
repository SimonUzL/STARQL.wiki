# PostgreSQL
Clone the repository and switch, the directory `/STARQL/Starqlpostgres/` and build the projekt. For this you need maven. If you have not installed it yet, then have a look under [[Preinstallations]].

````bash
user@master:~$ git clone git@github.com:SimonUzL/STARQL.git
user@master:~$ cd /STARQL/Starqlpostgres/
user@master:~$ mvn clean compile assembly:single
````

Start it with (You need the latest Java 8 version for it):
````
user@master:~$ java -jar target/Starqlpostgres-0.0.1-SNAPSHOT.jar
````

Results will be automatically saved as a table in the current database under the name `resultOfStarql` plus the current time stamp in milliseconds.
# Apache Spark
Clone the repository after you have set up [[Apache Hadoop|Hadoop Cluster Setup]] and [[Spark|Spark Cluster Setup]] correctly:
````bash
user@master:~$ git clone git@github.com:SimonUzL/STARQL.git
````

Switch to the directory `/STARQL/Spark/` and build the project with maven:
````bash
user@master:~$ cd /STARQL/Spark/
user@master:~$ mvn clean compile assembly:single
user@master:~$ mv target/INPUT /opt/INPUT/
````

Now you can run the application with the spark submit script:
````bash
user@master:~$ ./bin/spark-submit --class de.ifis.uzl.Spark.App --master://master:7077 INPUT.jar [] []
````