## Starting Hadoop cluster
* Starting the dfs and yarn (master)
  ```bash
  start-all.sh
  ```
  or
  ```bash
  $ start-dfs.sh              #Type Yes if anything asked
  $ start-yarn.sh
  $ mr-jobhistory-daemon.sh start historyserver
  ```
* Checking whether the Hadoop processes are running
  ```bash
  jps
  ```
  * Output On master:
    ```bash
    student@vm149:/$ jps
    3936 NameNode
    4699 Jps
    4221 SecondaryNameNode
    4429 ResourceManager
    ```
  * Output On Slaves:
    ```bash
    student@vm149:/$ jps
    2640 Jps
    2296 DataNode
    2507 NodeManager
    ```
  (Note: If you see any of the daemon not running, you can visit the log files to figure out the problem.The log files are located at `/usr/local/hadoop/logs`.
Eg: If you don't see datanode running,then you should look into `/usr/local/hadoop/logs/hadoop-hduser-datanode-ubuntu.log` and it should help you to debug the problem.)
* Review the data nodes:
  ```
  hdfs dfsadmin -report
  ```
* Check if home folder is created or not in hdfs
  ```bash
  $ hadoop fs -ls
  # or
  $ hdfs dfs -ls
  ```
  If you get an error or not found then
   ```bash
   $ hdfs dfs -mkdir -p /user/hduser
   ```
* Stop daemons with
  ```bash
  $ stop-all.sh
  ```

* Web interfaces:
  * NameNode - `http://localhost:50070`
  * ResourceManager - `http://localhost:8088`
  * MapReduce Job History server - `http://localhost:19888`

## Running a MapReduce job
* First we copy data files from local file system to HDFS.
  ```bash
  $ hadoop dfs -copyFromLocal /tmp/map-reduce-corpus /user/student/input
  $ hadoop dfs -ls /user/hduser
  ```
  **(Note: student is the username here)**

  Output:
  ```
  Found 1 items
  drwxr-xr-x   - student supergroup          0 2018-05-08 17:40 /user/student/input
  ```

  ```
  $ hadoop dfs -ls /user/student/input
  ```
  ```
  Found 3 items
  -rw-r--r--   3 student supergroup     674566 2011-03-10 11:38 /user/student/input/pg20417.txt
  -rw-r--r--   3 student supergroup    1573112 2011-03-10 11:38 /user/student/input/pg4300.txt
  -rw-r--r--   3 student supergroup    1423801 2011-03-10 11:38 /user/student/input/pg5000.txt
  ```
* now we run our job
  ```bash
  $ hadoop jar <your-job-file-goes-here>.jar
  ```
  To run the WordCount example job
    ```bash
    $ hadoop jar hadoop*examples*.jar wordcount /user/student/input /user/student/output
    # or
    $ hadoop jar /usr/local/hadoop/share/hadoop/mapreduce/hadoop-mapreduce-examples-2.8.5.jar wordcount /user/student/input /user/student/output
    ```
* Retrieve results from HDFS to local fs
  ```bash
  $ mkdir /tmp/hd-output   #makes a directory in local fs
  $ hadoop dfs -getmerge /user/student/output /tmp/hd-output
  ```