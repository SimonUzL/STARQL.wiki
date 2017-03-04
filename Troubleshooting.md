When something is not working correct you should check these things:

1. **Correct permissions**  
All these folders with its contents should be owned by the user starql in the group cluster:

    ````bash
    user@master:/opt$ ls -lha
    drwxr-xr-x 10 starql cluster 4,0K Jan 19 21:00 hadoop
    drwxr-xr-x  3 starql cluster 4,0K Jan 19 20:52 hadoop_tmp
    drwxr-xr-x 16 starql cluster 4,0K Mär  1 09:20 spark
    ````
2. **SSH**  
At the master node you should be able to connect to the master node:

    ````bash
    user@master:~$ sudo su starql
    starql@master:~$ ssh master
    ````

    Now you should be connect the the master node

    At the master node you should be able to connect to every slave node:
    ````bash
    user@master:~$ sudo su starql
    starql@master:~$ ssh slave00
    starql@master:~$ ssh slave01
    ...
    ````

3. **PostgreSQL**  
You should be able at every node to connect to PostgreSQL which is running at the master node. Try this at every node:

    ````bash
    sudo -u postgres psql -h master -p 5432 -U postgres
    ````
