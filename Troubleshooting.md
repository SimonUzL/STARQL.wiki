When something is not working correct you should check these things:

1. **Correct permissions**
All these folder with its content should be owned by the user starql in the group cluster:
````bash
user@master:/opt$ ls -lha
drwxr-xr-x 10 starql cluster 4,0K Jan 19 21:00 hadoop
drwxr-xr-x  3 starql cluster 4,0K Jan 19 20:52 hadoop_tmp
drwxr-xr-x 16 starql cluster 4,0K Mär  1 09:20 spark
````