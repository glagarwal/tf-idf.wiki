The process for multinode installation is the same as that of [Singlenode installation](Singlenode-Hadoop-installation).
Here is the process given to create a 3 node cluster system (1-Master, 2-slaves).
1. create 3 nodes (you can create VMs)
2. For each node follow the [Singlenode installation](Singlenode-Hadoop-installation) process.
3. Check if all these nodes are reachable from each other.
   * Get IP address of each node using the command `ifconfig`.
     The IP address will be the one listed in front of `inet` (eg.: `inet 172.17.152.170`).
   * try contacting other machines from every machine `ping <IP-address>`

     ex.:
     ```bash
     ping 172.17.152.171
     ```
     If you see packets being sent and received then they are reachable.
4. Assign name to these nodes.
   * update hostname file
     ```bash
     sudo vim /etc/hostname
     ```
     delete any entry, and update with the node name (for ex.: `master` or `slave1`)
   * Update hosts IPs on all the nodes
     ```bash
     sudo vim /etc/hosts
     ```
     add the IPs of all the node machines below the localhost IP
     ```bash
     172.17.152.169  master
     172.17.152.170  slave1
     172.17.152.171  slave2
     ```
   * Reboot the systems
     ```bash
     $ sudo reboot
     ```
   * ping using the names `ping slave2`
5. Check ssh connection
   * If the Slaves were not created by copy of the master then they all probably have different ssh authrized keys. 
     Copy the content of `.ssh/id_rsa.pub` (of master and slaves) to `.ssh/authorized_keys` (of all the slaves as well as master) in order to allow passwordless SSH.
   * This copying of key can also be done by the following command
     ```
     user@master:~$ ssh-copy-id -i $HOME/.ssh/id_rsa.pub user@slave1
     ```
   * check ssh
     ```
     ssh slave1
     exit
     ```
6. update the core-site.xml in all the nodes.

   `vim /usr/local/hadoop/etc/hadoop/core-site.xml`
   ```xml
   <property>
   <name>fs.default.name</name>
   <value>hdfs://master:9000</value>
   <description>The name of the default file system.  A URI whose
   scheme and authority determine the FileSystem implementation.  The
   uri's scheme determines the config property (fs.SCHEME.impl) naming
   the FileSystem implementation class.  The uri's authority is used to
   determine the host, port, etc. for a filesystem.</description>
   </property>
   ```
7. Update the hdfs-site.xml in all nodes.

   `vim /usr/local/hadoop/etc/hadoop/hdfs-site.xml`

   3 changes:
   * Replication is set to 2.
   * Namenode configured only in master
   * Datanode configured only in slave
   ```xml
   <property>
     <name>dfs.replication</name>
     <value>2</value>
     <description>Default block replication.
     The actual number of replications can be specified when the file is created.
     The default is used if replication is not specified in create time.
     </description>
   </property>
   ```
   Only for master:
   ```xml
   <property>
     <name>dfs.namenode.name.dir</name>
     <value>file:/usr/local/hadoop/yarn_data/hdfs/namenode</value>
   </property>
   ```
   Only for Slaves:
   ```xml
   <property>
     <name>dfs.datanode.data.dir</name>
     <value>file:/usr/local/hadoop/yarn_data/hdfs/datanode</value>
   </property>
   ```
8. Update yarn-site.xml in all nodes.

   (remove all properties of yarn if using hadoop 3.x.x)

   `vim /usr/local/hadoop/etc/hadoop/yarn-site.xml`
   ```xml
   <configuration>
   <property>
     <name>yarn.nodemanager.aux-services</name>
     <value>mapreduce_shuffle</value>
   </property>
   <property>
     <name>yarn.nodemanager.aux-services.mapreduce.shuffle.class</name>
     <value>org.apache.hadoop.mapred.ShuffleHandler</value>
   </property>
   <property>
     <name>yarn.resourcemanager.resource-tracker.address</name>
     <value>master:8025</value>
   </property>
   <property>
     <name>yarn.resourcemanager.scheduler.address</name>
     <value>master:8030</value>
   </property>
   <property>
     <name>yarn.resourcemanager.address</name>
     <value>master:8040</value>
   </property>
   </configuration>
   ```
9. Update mapred-site.xml (in all nodes)

   (remove `mapreduce.framework.name` property if using hadoop 3.x.x)

   `vim /usr/local/hadoop/etc/hadoop/mapred-site.xml`
   ```xml
   <property>
     <name>mapreduce.framework.name</name>
     <value>yarn</value>
   </property>
   <property>
     <name>mapreduce.jobhistory.address</name>
     <value>master:10020</value>
   </property>
   ```
10. Edit a file called slaves (on master only)
    
    `vim /usr/local/hadoop/etc/hadoop/slaves`

    Any entry related to localhost can be deleted.
    ```
    slave1
    slave2
    ```
11. Similarly edit the masters file (on master only)
    
    `vim /usr/local/hadoop/etc/hadoop/masters`

    ```
    master
    ```
12. Recreate Namenode folder (on master only)
    ```
    sudo rm -rf /usr/local/hadoop/yarn_data
    sudo mkdir -p /usr/local/hadoop/yarn_data/hdfs/namenode
    sudo chown -R <username>:hadoop /usr/local/hadoop/yarn_data/
    sudo chmod 777 /usr/local/hadoop/yarn_data/hdfs/namenode
    ```
13. Recreate Datanode folder (on all Slaves only)
    ```
    sudo rm -rf /usr/local/hadoop/yarn_data
    sudo mkdir -p /usr/local/hadoop/yarn_data/hdfs/datanode
    sudo chown -R <username>:hadoop /usr/local/hadoop/yarn_data/
    sudo chmod 777 /usr/local/hadoop/yarn_data/hdfs/datanode
    ```
14. Format the namenode (master)
    ```
    hdfs namenode -format
    ```

# References
* [Hadoop Multi-Node Cluster setup](https://data-flair.training/blogs/hadoop-2-6-multinode-cluster-setup/)
* [Running Hadoop On Ubuntu Linux - Multi-Node Cluster](https://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-multi-node-cluster/)
* [Youtube video for Multi Node Hadoop installation on Ubuntu](https://www.youtube.com/watch?v=RWzJoTWv9M4) 