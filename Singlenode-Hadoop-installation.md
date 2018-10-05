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
    ssh-keygen -t rsa
    ```
    keep on hitting enter till you see a final message
  * copy public key to authorized file and edit permission
    ```bash
    cat ~/.ssh/id_rsa.pub>> ~/.ssh/authorized_keys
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
  sudo mv ~Desktop/hadoop-2.8.5.tar.gz /usr/local
  cd usr/local
  sudo tar -xzvf hadoop-2.8.5.tar.gz
  sudo rm hadoop-2.8.5.tar.gz
  sudo ln -s hadoop-2.8.5 hadoop    #this gives the folder an alias, you can directly do cd hadoop
  sudo chown -R hduser:hadoop hadoop-2.8.5
  sudo chmod 777 hadoop-2.8.5
  ```
* Edit hadoop-env.sh and configure Java
  ```bash
  sudo vim /usr/local/hadoop/etc/hadoop/hadoop-env.sh
  ```
  run the command `readlink -f /usr/bin/java | sed "s:bin/java::"` to get java path
  and add the following to the end of the file
  ```bash
  # export HADOOP_OPTS= -Djava.net.preferIPv4Stack=true
  # export HADOOP_HOME_WARN_SUPPRESS = "TRUE"
  export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64/      # put the path received from the above command.
  ```
  (Note: In hadoop 2.6, the location is /usr/local/hadoop/**conf**/hadoop-env.sh)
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
  export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64/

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
  export PATH=$PATH:$HADOOP_HOME/sbin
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
  vim /usr/local/hadoop/etc/hadoop/hdfs-site.xml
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
  Open a new terminal (Run command `bash` if hadoop command is not found)
  ```bash
  $ hadoop namenode -format
  ```


# For MacOS
* Refer this [link](https://isaacchanghau.github.io/post/install_hadoop_mac/)

# References
* [Installing standalone Hadoop](https://www.digitalocean.com/community/tutorials/how-to-install-hadoop-in-stand-alone-mode-on-ubuntu-18-04)
* [Running Hadoop On Ubuntu Linux - Single-Node Cluster](https://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-single-node-cluster/)
* [Youtube video for Single Node Hadoop installation on Ubuntu](https://www.youtube.com/watch?v=f6cuNc5S7L0)
* [Running Hadoop On Ubuntu Linux - Multi-Node Cluster](https://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-multi-node-cluster/)
* [Youtube video for Multi Node Hadoop installation on Ubuntu](https://www.youtube.com/watch?v=RWzJoTWv9M4) 