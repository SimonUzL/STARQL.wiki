<p align="center">
  <img src="https://github.com/SimonUzL/STARQL/blob/master/Images/cluster.png" alt="Cluster example visualization"/>
</p>

You can use the Example Data under `STARQL/Example` from the repository for a first run. It consists of a PostgreSQL Backup, STARQL Queries, OWL-File and a OBDA-File.

Make sure you have no Database with the name `sport`. Then you can restore  the PostgreSQL Backup `Data.sql` with the command:
````bash
user@master:~$ sudo -u postgres psql < Data.sql
````
