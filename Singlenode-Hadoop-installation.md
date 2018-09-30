# For a Ubuntu Linux system
## Prerequisite
(you may skip this and directly go to [hadoop installation](#hadoop-installation))
* check user by the command `whoami`, if not root then change to the root user:
  ```bash
  sudo su
  ```
* create a group
  ```bash
  sudo addgroup hadoop
  ```
* now create a separate user for hadoop just to avoid any interference with your personal system.
  ```bash
  sudo adduser hduser
  ```
* Add this user to the hadoop group we created above
  ```bash
  sudo adduser hduser hadoop
  ```
* this user is a normal user and doesn't have root priviledges, so add to sudoers list
  ```bash
  sudo visudo
  ```
  add the following line under \#\#Allow member of group sudo to execute any command anywhere
  ```bash
  hduser ALL=(ALL)ALL
  ```
  Press ctrl+x
* Login to the system as `hduser`.
* Install Java
  ```
  sudo apt-get install default-jdk
  java -version
  ```
* Configure SSH
  * If ssh is not installed on your machine then
    ```bash
    sudo apt-get install openssh-server
    ```
  * Generate SSH key for communication
    ```bash
    sudo ssh-keygen -t rsa
    ```
    keep on hitting enter till you see a final message
  * copy public key to authorized file and edit permission
    ```bash
    cat ~.ssh/id_rsa.pub>> ~/.ssh/authorized_keys
    chmod 700 ~/.ssh/authorized_keys
    ```
  * If ssh is not running then start it
    ```bash
    sudo /etc/init.d/ssh restart
    ```
  * Test ssh
    ```bash
    ssh localhost
    ```
    If asked to enter password, then something went wrong in the above steps.
* Disable IPV6
  Hadoop doesn't support it on Ubuntu.
  ```
  sudo vim /etc/sysctl.conf
  ```
  then copy the below code at the end of the file opened
  ```config
  # disable ipv6
  net.ipv6.conf.all.disable_ipv6 = 1
  net.ipv6.conf.default.disable_ipv6 = 1
  net.ipv6.conf.lo.disable_ipv6 = 1
  ```
  You can check disabling of IPV6 by:
  ```
  cat /proc/sys/net/ipv6/conf/all/disable_ipv6
  ```
  Output should be 1.

## Hadoop Installation
* Download [Hadoop](https://hadoop.apache.org/releases.html) (hadoop-x.y.z.tar.gz) and save it to hduser/Desktop
* Move it to /usr/local
  ```bash
  sudo mv ~Desktop/hadoop-2.7.2.tar.gz /usr/local
  cd usr/local
  sudo tar -xzvf hadoop-2.7.2.tar.gz
  sudo rm hadoop-2.7.2.tar.gz
  sudo ln -s hadoop-2.7.2 hadoop    #this gives the folder an alias, you can directly do cd hadoop
  sudo chown -R hduser:hadoop hadoop-2.7.2
  sudo chmod 777 hadoop-2.7.2
  ```
* Edit hadoop-env.sh and configure Java
  ```bash
  sudo vim /usr/local/hadoop/etc/hadoop/hadoop-env.sh
  ```
  and add the following to the end of the file
  ```bash
  export HADOOP_OPTS= -Djava.net.preferIPv4Stack=true
  export HADOOP_HOME_WARN_SUPPRESS = "TRUE"
  export JAVA_HOME=/usr/local/java/jdkx.x.x_xx   #put correct version of java
  ```
  (Note: In hadoop 2.6, the location is /usr/local/hadoop/conf/hadoop-env.sh)
* Update $HOME/.bashrc
  ```bash
  vim ~/.bashrc

  ```
  and add the following to the end of the file
  ```bash
  # Set Hadoop-related environment variables
  export HADOOP_HOME=/usr/local/hadoop
  export HADOOP_PREFIX=/usr/local/hadoop
  export HADOOP_MAPRED_HOME=${HADOOP_HOME}
  export HADOOP_COMMON_HOME=${HADOOP_HOME}
  export HADOOP_HDFS_HOME=${HADOOP_HOME}
  export HADOOP_YARN_HOME=${HADOOP_HOME}
  export HADOOP_CONF_DIR=${HADOOP_HOME}/etc/hadoop

  # Native Path
  export HADOOP_COMMON_LIB_NATIVE_DIR=${HADOOP_PREFIX}/lib/native
  export HADOOP_OPTS="-Djava.library.path=$HADOOP_PREFIX/lib"

  # Set JAVA_HOME
  export JAVA_HOME=/usr/local/java/jdk1.8.0_91     # use the correct jdk version

  # Some convenient aliases and functions for running Hadoop-related commands
  unalias fs &> /dev/null
  alias fs="hadoop fs"
  unalias hls &> /dev/null
  alias hls="fs -ls"

  # If you have LZO compression enabled in your Hadoop cluster and
  # compress job outputs with LZOP (not covered in this tutorial):
  # Conveniently inspect an LZOP compressed file from the command
  # line; run via:
  #
  # $ lzohead /hdfs/path/to/lzop/compressed/file.lzo
  #
  # Requires installed 'lzop' command.
  #
  # $ lzohead () { hadoop fs -cat $1 | lzop -dc | head -1000 | less }

  # Add Hadoop bin/ directory to PATH
  export PATH=$PATH:$HADOOP_HOME/bin
  ```
## Configuring the Hadoop data storage directory
* create hadoop tmp direcotry for hdfs
  ```bash
  $ sudo mkdir -p /app/hadoop/tmp
  $ sudo chown -R hduser:hadoop /app/hadoop/tmp
  # ...and if you want to tighten up security, chmod from 755 to 750...
  $ sudo chmod -R 777 /app/hadoop/tmp
  ```
* Update yarn-site.xml
  ```bash
  vim /usr/local/hadoop/etc/hadoop/yarn-site.xml
  ```
  Add the following snippets between the \<configuration\> ... \</configuration\> tags
  ```xml
  <property>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
  </property>
  <property>
    <name>yarn.nodemanager.aux-services.mapreduce.shuffle.class</name>
    <value>org.apache.hadoop.mapred.ShuffleHandler</value>
  </property>
  ```
* Update core-site.xml
  ```bash
  vim /usr/local/hadoop/etc/hadoop/core-site.xml
  ```
  Add the following snippets between the \<configuration\> ... \</configuration\> tags
  ```xml
  <property>
    <name>hadoop.tmp.dir</name>
    <value>/app/hadoop/tmp</value>
    <description>A base for other temporary directories.</description>
  </property>

  <property>
    <name>fs.default.name</name>
    <value>hdfs://localhost:9000</value>
    <description>The name of the default file system.  A URI whose
    scheme and authority determine the FileSystem implementation.  The
    uri's scheme determines the config property (fs.SCHEME.impl) naming
    the FileSystem implementation class.  The uri's authority is used to
    determine the host, port, etc. for a filesystem.</description>
  </property>
  ```
* Update mapred-site.xml
  If it doesn't exist then copy from the template
  ```bash
  cp /usr/local/hadoop/etc/hadoop/mapred-site.xml.template /usr/local/hadoop/etc/hadoop/mapred-site.xml
  ```
  Add the following snippets between the \<configuration\> ... \</configuration\> tags
  ```xml
  <property>
    <name>mapreduce.framework.name</name>
    <value>yarn</value>  
  </property>
  <property>
    <name>mapreduce.jobhistory.address</name>
    <value>localhost:10020</value>
  </property>
  ```
  or
  ```xml
  <property>
    <name>mapred.job.tracker</name>
    <value>localhost:54311</value>
    <description>The host and port that the MapReduce job tracker runs
    at.  If "local", then jobs are run in-process as a single map
    and reduce task.
    </description>
  </property>
  ```
* create directory where hadoop will store its work.
  ```bash
  $ sudo mkdir -p /usr/local/hadoop/yarn_data/hdfs/namenode
  $ sudo mkdir -p /usr/local/hadoop/yarn_data/hdfs/datanode

  $ sudo chmod 777 /usr/local/hadoop/yarn_data/hdfs/namenode
  $ sudo chmod 777 /usr/local/hadoop/yarn_data/hdfs/datanode

  $ sudo chown -R hduser:hadoop /usr/local/hadoop/yarn_data/hdfs/namenode
  $ sudo chown -R hduser:hadoop /usr/local/hadoop/yarn_data/hdfs/datanode
  ```
* Update hdfs-site.xml
  ```bash
  cp /usr/local/hadoop/etc/hadoop/mapred-site.xml.template /usr/local/hadoop/etc/hadoop/mapred-site.xml
  ```
  Add the following snippets between the \<configuration\> ... \</configuration\> tags
  ```xml
  <property>
    <name>dfs.replication</name>
    <value>1</value>
    <description>Default block replication.
    The actual number of replications can be specified when the file is created.
    The default is used if replication is not specified in create time.
    </description>
  </property>
  <property>
    <name>dfs.namenode.name.dir</name>
    <value>file:/usr/local/hadoop/yarn_data/hdfs/namenode</value>
  </property>
  <property>
    <name>dfs.datanode.data.dir</name>
    <value>file:/usr/local/hadoop/yarn_data/hdfs/datanode</value>
  </property>
  ```
* Formatting the namenode
  Open a new terminal
  ```bash
  $ hadoop namenode -format
  ```
## Starting Hadoop cluster
* Test your cluster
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
  (Note: If you see any of the daemon not running, you can visit the log files to figure out the problem.The log files are located at `/usr/local/hadoop/logs`.
Eg: If you don't see datanode running,then you should look into `/usr/local/hadoop/logs/hadoop-hduser-datanode-ubuntu.log` and it should help you to debug the problem.)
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
  hduser@ubuntu:/usr/local/hadoop$ hadoop dfs -copyFromLocal /tmp/dataFiles /user/hduser/dataFiles
  hduser@ubuntu:/usr/local/hadoop$ hadoop dfs -ls /user/hduser
  Found 1 items
  drwxr-xr-x   - hduser supergroup          0 2018-05-08 17:40 /user/hduser/dataFiles
  hduser@ubuntu:/usr/local/hadoop$ hadoop dfs -ls /user/hduser/dataFiles
  Found 3 items
  -rw-r--r--   3 hduser supergroup     674566 2011-03-10 11:38 /user/hduser/dataFiles/pg20417.txt
  -rw-r--r--   3 hduser supergroup    1573112 2011-03-10 11:38 /user/hduser/dataFiles/pg4300.txt
  -rw-r--r--   3 hduser supergroup    1423801 2011-03-10 11:38 /user/hduser/dataFiles/pg5000.txt
  ```
* now we run our job
  ```bash
  $ hadoop jar <your-job-file-goes-here>.jar
  ```
  To run the WordCount example job
    ```bash
    $ hadoop jar hadoop*examples*.jar wordcount /user/hduser/dataFiles /user/hduser/file-output
    ```
* Retrieve results from HDFS to local fs
  ```bash
  $ mkdir /tmp/hd-output   #makes a directory in local fs
  $ hadoop dfs -getmerge /user/hduser/file-output /tmp/hd-output
  ```


# For MacOS


# References
* [Running Hadoop On Ubuntu Linux - Single-Node Cluster](https://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-single-node-cluster/)
* [Youtube video for Single Node Hadoop installation on Ubuntu](https://www.youtube.com/watch?v=f6cuNc5S7L0)
* [Running Hadoop On Ubuntu Linux - Multi-Node Cluster](https://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-multi-node-cluster/)
* [Youtube video for Multi Node Hadoop installation on Ubuntu](https://www.youtube.com/watch?v=RWzJoTWv9M4) 
* [mac]()