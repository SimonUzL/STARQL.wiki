<p align="center">
  <img src="https://github.com/SimonUzL/STARQL/blob/master/Images/cluster.png" alt="Cluster example visualization"/>
</p>

You can install PostgreSQL or use a running instance of PostgreSQL:
````bash
user@master:~$ sudo apt-get install postgres
````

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