# What is Hadoop?
Hadoop is the backbone of Big Data Operations. It is made up of modules, each having its own function.

1. ### Distributed File System
It helps in storing the data in an easily accessible format across linked storage devices. 

2. ### Map Reduce
Reads the database and puts it in a format suitable for analysis (Map) and performs mathematical operations on it. (Reduce)

3. ### Hadoop Common
Provides tools in Java needed by the user to read the data stored under Hadoop File System.

4. ### Yarn
Manages the resources of the system storing the data and running the analysis.


# INSTALL HADOOP 2.6.5 SINGLE NODE CLUSTER ON UBUNTU


### Update the source-list
`tanya@tanya:~$ sudo apt-get update`

### Install Java. 
The OpenJDK Project is the default version of Java

`tanya@tanya:~$ sudo apt-get install default-jdk`

### To check that Java is successfully installed
`tanya@tanya:~$ java --version`
```
openjdk version "1.8.0_111"
OpenJDK Runtime Environment (build 1.8.0_111-8u111-b14-2ubuntu0.16.04.2-b14)
OpenJDK 64-Bit Server VM (build 25.111-b14, mixed mode)
```

### Add a dedicated Hadoop user
`tanya@tanya:~$ sudo addgroup hadoop`
```
Adding group `hadoop' (GID 1001) ...
Done.
```

In the following command, just press Enter so that the default value is taken. Lastly, press Y

`tanya@tanya:~$ sudo adduser --ingroup hadoop hduser`
```
Adding user `hduser' ...
Adding new user `hduser' (1001) with group `hadoop' ...
Creating home directory `/home/hduser' ...
Copying files from `/etc/skel' ...
Enter new UNIX password: 
Retype new UNIX password: 
passwd: password updated successfully
Changing the user information for hduser
Enter the new value, or press ENTER for the default
	Full Name []: 
	Room Number []: 
	Work Phone []: 
	Home Phone []: 
	Other []: 
Is the information correct? [Y/n] Y
```


### Check if Hadoop group and Hadoop User has been created
`tanya@tanya:~$ groups hduser`

```
hduser : hadoop
```

### Installing SSH
We install SSH because the hadoop control scripts rely on SSH to peform cluster-wide operations
SSH has two main components : 
1. ssh : Command used to connect to remote machines (clients)
2. sshd : The daemon that is running on the server and allows clients to connect to the server.


`tanya@tanya:~$ sudo apt-get install ssh`

### Check if SSH is set up properly


`tanya@tanya:~$ which ssh`

```
/usr/bin/ssh
```

`tanya@tanya:~$ which sshd`

```
/usr/sbin/sshd
```

### Create and set up SSH Certificates
We need to configure SSH access to localhost
Hadoop uses SSH (to access its nodes) which would normally require the user to enter a password. However, this requirement can be eliminated by creating and setting up SSH certificates using the following commands. If asked for a filename just leave it blank and press the enter key to continue.


`tanya@tanya:~$ su hduser`
```
Password: 
Generating public/private rsa key pair.
Enter file in which to save the key (/home/hduser/.ssh/id_rsa): 
Created directory '/home/hduser/.ssh'.
Your identification has been saved in /home/hduser/.ssh/id_rsa.
Your public key has been saved in /home/hduser/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:/M18Dv+ku5js8npZvYi45Fr4F84SzoqXBUO5xAfo+/8 hduser@tanya
The key's randomart image is:
+---[RSA 2048]----+
|      o.o        |
|     . = .       |
|    . o o        |
|     . =         |
|      . S       .|
|     .  .+ +    o|
|      ..=o* * .oo|
|      .+== *.B++ |
|     ..o+==EB*B+.|
+----[SHA256]-----+
```

If a key is not generated, execute the following command to generate the key and then proceed with the previous command.


`tanya@tanya:~$ ssh-keygen -t rsa`

After generating the key for hduser, we enter into hduser. 


`hduser@tanya:~$ /home/k$ cat $HOME/.ssh/id_rsa.pub >> $HOME/.ssh/authorized_keys`

### Check if SSH works


`hduser@tanya:~$ ssh localhost`

```
The authenticity of host 'localhost (127.0.0.1)' can't be established.
ECDSA key fingerprint is SHA256:e8SM2INFNu8NhXKzdX9bOyKIKbMoUSK4dXKonloN8JY.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'localhost' (ECDSA) to the list of known hosts.
Welcome to Ubuntu 16.04.1 LTS (GNU/Linux 4.4.0-47-generic x86_64)
...
```

### Finally, Installing Hadoop.


This commands fetches the tar file for the required hadoop version. 

`hduser@tanya:~$ wget http://mirrors.sonic.net/apache/hadoop/common/hadoop-2.6.5/hadoop-2.6.5.tar.gz`

Extract the hadoop file


`hduser@tanya:~$ tar xvzf hadoop-2.6.5.tar.gz`

We want to move the Hadoop installation to the /usr/local/hadoop directory. So, we should create the directory first:


`hduser@tanya:~$ sudo mkdir -p /usr/local/hadoop`

```
[sudo] password for hduser: 
hduser is not in the sudoers file. This incident will be reported.
```

We need to check if hduser is in the sudo group


`hduser@tanya:~$ sudo -v`

```
Sorry, user hduser may not run sudo on laptop.
```

To add hduser to the sudo group, login as root user and add hduser to the sudo group


`hduser@tanya:~/hadoop-2.6.5$ su tanya`


`tanya@tanya:/home/hduser$ sudo adduser hduser sudo`

```
[sudo] password for tanya: 
Adding user 'hduser' to group 'sudo' ...
Adding user hduser to group sudo
Done.
```

Since hduser has root priviledges now, we can move hadoop installation to /usr/local/hadoop without any problems

`tanya@tanya:/home/hduser$ sudo su hduser`


`hduser@tanya:~/hadoop-2.6.5$ sudo mv * /usr/local/hadoop`


`hduser@tanya:~/hadoop-2.6.5$ sudo chown -R hduser:hadoop /usr/local/hadoop`


### Setting up Configuration Files


The following files should to be modified to complete the Hadoop setup:

   1. ~/.bashrc
   2. /usr/local/hadoop/etc/hadoop/hadoop-env.sh
   3. /usr/local/hadoop/etc/hadoop/core-site.xml
   4. /usr/local/hadoop/etc/hadoop/mapred-site.xml.template
   5. /usr/local/hadoop/etc/hadoop/hdfs-site.xml

### Editing ~/.bashrc


Before editing the .bashrc file in hduser's home directory, we need to find the path where Java has been installed to set the JAVA_HOME environment variable using the following command:

`hduser@tanya:~$ update-alternatives --config java`

```
There is only one alternative in link group java (providing /usr/bin/java): /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java

Nothing to configure.
```

Append the following at the end of ~/.bashrc file

`hduser@tanya:~$ sudo nano ~/.bashrc`

```
#HADOOP VARIABLES START
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export HADOOP_INSTALL=/usr/local/hadoop
export PATH=$PATH:$HADOOP_INSTALL/bin
export PATH=$PATH:$HADOOP_INSTALL/sbin
export HADOOP_MAPRED_HOME=$HADOOP_INSTALL
export HADOOP_COMMON_HOME=$HADOOP_INSTALL
export HADOOP_HDFS_HOME=$HADOOP_INSTALL
export YARN_HOME=$HADOOP_INSTALL
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_INSTALL/lib/native
export HADOOP_OPTS="-Djava.library.path=$HADOOP_INSTALL/lib"
#HADOOP VARIABLES END
```

`hduser@tanya:~$ source ~/.bashrc`

### Editing /usr/local/hadoop/etc/hadoop/hadoop-env.sh


`hduser@tanya:~$ sudo nano /usr/local/hadoop/etc/hadoop/hadoop-env.sh`

Add the following at the end of the file:

```
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
```

### Editing /usr/local/hadoop/etc/hadoop/core-site.xml


`hduser@tanya:~$ sudo mkdir -p /app/hadoop/tmp`

`hduser@tanya:~$ sudo chown hduser:hadoop /app/hadoop/tmp`

Open the file and add the following between <configuration></configuration> tag


`hduser@tanya:~$ sudo nano /usr/local/hadoop/etc/hadoop/core-site.xml`

```
<configuration>
 <property>
  <name>hadoop.tmp.dir</name>
  <value>/app/hadoop/tmp</value>
  <description>A base for other temporary directories.</description>
 </property>

 <property>
  <name>fs.default.name</name>
  <value>hdfs://localhost:54310</value>
  <description>The name of the default file system.  A URI whose
  scheme and authority determine the FileSystem implementation.  The
  uri's scheme determines the config property (fs.SCHEME.impl) naming
  the FileSystem implementation class.  The uri's authority is used to
  determine the host, port, etc. for a filesystem.</description>
 </property>
</configuration>


```


### Editing /usr/local/hadoop/etc/hadoop/mapred-site.xml


`hduser@tanya:~$ cp /usr/local/hadoop/etc/hadoop/mapred-site.xml.template /usr/local/hadoop/etc/hadoop/mapred-site.xml`

The /usr/local/hadoop/etc/hadoop/mapred-site.xml file is used to specify which framework is being used for MapReduce. We need to enter the following content in between the <configuration></configuration> tag

```
<configuration>
 <property>
  <name>mapred.job.tracker</name>
  <value>localhost:54311</value>
  <description>The host and port that the MapReduce job tracker runs
  at.  If "local", then jobs are run in-process as a single map
  and reduce task.
  </description>
 </property>
</configuration>

```

### Editing  /usr/local/hadoop/etc/hadoop/hdfs-site.xml


The /usr/local/hadoop/etc/hadoop/hdfs-site.xml file needs to be configured for each host in the cluster that is being used. It specifies the directories which will be used as the namenode and the datanode on that host.

Before editing this file, we need to create two directories which will contain the namenode and the datanode for this Hadoop installation.

This can be done using the following commands:


`hduser@tanya:~$ sudo mkdir -p /usr/local/hadoop_store/hdfs/namenode`



`hduser@tanya:~$ sudo mkdir -p /usr/local/hadoop_store/hdfs/datanode`



`hduser@tanya:~$ sudo chown -R hduser:hadoop /usr/local/hadoop_store`

Open the file and enter the following between <configuration></configuration> tag


`hduser@tanya:~$ sudo nano /usr/local/hadoop/etc/hadoop/hdfs-site.xml`

```
<configuration>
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
   <value>file:/usr/local/hadoop_store/hdfs/namenode</value>
 </property>
 <property>
   <name>dfs.datanode.data.dir</name>
   <value>file:/usr/local/hadoop_store/hdfs/datanode</value>
 </property>
</configuration>
```

### Format the New Hadoop Filesystem


`hduser@tanya:~$ hadoop namenode -format`

```
DEPRECATED: Use of this script to execute hdfs command is deprecated.
Instead use the hdfs command for it.

21/02/18 20:06:30 INFO namenode.NameNode: STARTUP_MSG: 
/************************************************************
STARTUP_MSG: Starting NameNode
STARTUP_MSG:   host = tanya/127.0.1.1
STARTUP_MSG:   args = [-format]
STARTUP_MSG:   version = 2.6.5
...
...
...
21/02/18 20:06:38 INFO util.ExitUtil: Exiting with status 0
21/02/18 20:06:38 INFO namenode.NameNode: SHUTDOWN_MSG: 
/************************************************************
SHUTDOWN_MSG: Shutting down NameNode at tanya/127.0.1.1
************************************************************/
```


### Starting Hadoop


`tanya@tanya:~$ cd /usr/local/hadoop/sbin`

`tanya@tanya:/usr/local/hadoop/sbin$ ls`

```
distribute-exclude.sh    start-all.cmd        stop-balancer.sh
hadoop-daemon.sh         start-all.sh         stop-dfs.cmd
hadoop-daemons.sh        start-balancer.sh    stop-dfs.sh
hdfs-config.cmd          start-dfs.cmd        stop-secure-dns.sh
hdfs-config.sh           start-dfs.sh         stop-yarn.cmd
httpfs.sh                start-secure-dns.sh  stop-yarn.sh
kms.sh                   start-yarn.cmd       yarn-daemon.sh
mr-jobhistory-daemon.sh  start-yarn.sh        yarn-daemons.sh
refresh-namenodes.sh     stop-all.cmd
slaves.sh                stop-all.sh
```

`tanya@tanya:/usr/local/hadoop/sbin$ sudo su hduser`

`hduser@tanya:/usr/local/hadoop/sbin$ start-all.sh`

```
21/02/18 20:24:52 WARN util.NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
Starting namenodes on [localhost]
localhost: starting namenode, logging to /usr/local/hadoop/logs/hadoop-hduser-namenode-laptop.out
localhost: starting datanode, logging to /usr/local/hadoop/logs/hadoop-hduser-datanode-laptop.out
Starting secondary namenodes [0.0.0.0]
The authenticity of host '0.0.0.0 (0.0.0.0)' can't be established.
ECDSA key fingerprint is SHA256:e9SM2INFNu8NhXKzdX9bOyKIKbMoUSK4dXKonloN7JY.
Are you sure you want to continue connecting (yes/no)? yes
0.0.0.0: Warning: Permanently added '0.0.0.0' (ECDSA) to the list of known hosts.
0.0.0.0: starting secondarynamenode, logging to /usr/local/hadoop/logs/hadoop-hduser-secondarynamenode-laptop.out
21/02/18 20.25.01 WARN util.NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
```

### We can check if it's really up and running:


`hduser@tanya:/usr/local/hadoop/sbin$ jps`

```
14306 DataNode
14660 ResourceManager
14505 SecondaryNameNode
14205 NameNode
14765 NodeManager
15166 Jps
```

To ensure that Hadoop is installed properly, all the above 6 things should show up. If even one of them is missing, Hadoop won't work. Some of the solutions are given below : 

### If namenode doesn't show up
`hduser@tanya:~$ ps aux | grep -i namenode`


`hduser@tanya:~$ stop-all.sh`


`hduser@tanya:~$ hadoop namenode -format`


`hduser@tanya:~$ start-all.sh`


`hduser@tanya:~$ jps` 


### Sometimes, the following error is encountered with respect to datanode


`FATAL org.apache.hadoop.hdfs.server.datanode.DataNode: Exception in secureMain java.io.IOException: All directories in dfs.datanode.data.dir are invalid: "/usr/local/hadoop_store/hdfs/datanode/"` 


This error may be due to wrong permissions for /usr/local/hadoop_store/hdfs/datanode/ folder.

Remove the contents of /usr/local/hadoop_store/hdfs folder:

`sudo rm -r /usr/local/hadoop_store/hdfs/*`

Change folder permission:

`sudo chmod -R 755 /usr/local/hadoop_store/hdfs`

Now, start the hadoop processes. It should work.

### To stop hadoop services


`hduser@tanya:~$ stop-all.sh`







