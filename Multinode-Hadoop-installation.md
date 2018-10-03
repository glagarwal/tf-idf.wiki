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
   * 
     ```bash
     sudo vim /etc/hosts
     ```
   * delete any entry, and update with the node name (for ex.: `master` or `slave1`)
