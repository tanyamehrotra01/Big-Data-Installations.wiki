# What is Hive?
Hive is a data warehouse infrastructure tool to process structured data in Hadoop. It resides on top of Hadoop to summarize Big Data, and makes querying and analyzing easy.

## Features Of Hive
1. It stores schema in a database and processed data into HDFS.
2. Language used for querying is SQL type called HiveSQL.
3. It is fast, scalable, and extensible. 

# Hive 2.1.0 Installation on Ubuntu 16.04
 
Make sure you have installed Hadoop before proceeding with Hive.

Start hadoop by the following command
```
hduser@tanya:/usr/local/hadoop/sbin$ start-all.sh
```
```
hduser@tanya:/usr/local/hadoop/sbin$ jps
14306 DataNode
14660 ResourceManager
14505 SecondaryNameNode
14205 NameNode
14765 NodeManager
15166 Jps
```
Download the tar.gz file for the required Hive version
```
hduser@tanya:/tmp$ wget http://www-us.apache.org/dist/hive/hive-2.1.0/apache-hive-2.1.0-bin.tar.gz
```

Unzip it

```
hduser@laptop:/tmp$ sudo tar xvzf apache-hive-2.1.0-bin.tar.gz -C /usr/local
```

Open ~/.bashrc file to set up the environment variable for HIVE_HOME. Append the following at the end of the file.

```
export HIVE_HOME=/usr/local/apache-hive-2.1.0-bin
export HIVE_CONF_DIR=/usr/local/apache-hive-2.1.0-bin/conf
export PATH=$HIVE_HOME/bin:$PATH
export CLASSPATH=$CLASSPATH:/usr/local/hadoop/lib/*:.
export CLASSPATH=$CLASSPATH:/usr/local/apache-hive-2.1.0-bin/lib/*:.
```

Activate the new setting for Hive

```
hduser@tanya:/usr/local/apache-hive-2.1.0-bin$ source ~/.bashrc
```

### Creating Hive warehouse directory
We must have Hadoop in our path since Hive uses Hadoop.

```
$ echo $HADOOP_HOME
/usr/local/hadoop
```

In addition, we must use below HDFS commands to create /tmp and /user/hive/warehouse (aka hive.metastore.warehouse.dir) and set them chmod g+w before we can create a table in Hive:

```
hduser@tanya:~$ hdfs dfs -ls /
drwxr-xr-x   - hduser supergroup          0 2018-04-24 11:17 /hbase
drwx------   - hduser supergroup          0 2018-04-20 16:04 /tmp
drwxr-xr-x   - hduser supergroup          0 2018-04-20 09:13 /user

hduser@tanya:~$ hdfs dfs -mkdir /user/hive/warehouse
hduser@tanya:~$ hdfs dfs -chmod g+w /tmp
hduser@tanya:~$ hdfs dfs -chmod g+w /user/hive/warehouse

hduser@tanya:~$ hdfs dfs -ls /
drwxr-xr-x   - hduser supergroup          0 2018-04-23 11:17 /hbase
drwx-w----   - hduser supergroup          0 2018-04-20 16:04 /tmp
drwxr-xr-x   - hduser supergroup          0 2018-04-23 17:18 /user

hduser@tanya:~$ hdfs dfs -ls /user
drwxr-xr-x   - hduser supergroup          0 2018-04-18 23:23 /user/hduser
drwxr-xr-x   - hduser supergroup          0 2018-04-23 17:20 /user/hive
```
The directory warehouse is the location to store the table or data related to hive, and the temporary directory tmp is the temporary location to store the intermediate result of processing.

### Configuring Hive
We need to make some edits in hive-env.sh file present in the $HIVE_HOME/conf directory. A template file is already present. Copy the template file.

```
hduser@tanya:~$ cd $HIVE_HOME/conf
hduser@tanya:/usr/local/apache-hive-2.1.0-bin/conf$ sudo cp hive-env.sh.template hive-env.sh
```
Append the following line at the end of hive-env.sh file.
```
export HADOOP_HOME=/usr/local/hadoop
```
Here, Hive installation is completed. Next step is to use an external database server to configure Metastore. Here, we use Apache Derby database. 

### Downloading Apache Derby

```
$ cd /tmp

$ wget http://archive.apache.org/dist/db/derby/db-derby-10.13.1.1/db-derby-10.13.1.1-bin.tar.gz

$ sudo tar xvzf db-derby-10.13.1.1-bin.tar.gz -C /usr/local
```

Set up the Derby enviroment by appending the following lines at the end of ~/.bashrc file

```
export DERBY_HOME=/usr/local/db-derby-10.13.1.1-bin
export PATH=$PATH:$DERBY_HOME/bin
export CLASSPATH=$CLASSPATH:$DERBY_HOME/lib/derby.jar:$DERBY_HOME/lib/derbytools.jar
```

Create a directory named "data" in $DERBY_HOME directory to store the Metastore data.
```
$ sudo mkdir $DERBY_HOME/data
```

### Configure Hive Metastore 
Metastore specifies where the database is stored. This can be done by editing hive-site.xml file, present in the $HIVE_HOME/conf directory.

```
hduser@tanya:~$ cd $HIVE_HOME/conf

hduser@tanya:/usr/local/apache-hive-2.1.0-bin/conf$ sudo cp hive-default.xml.template hive-site.xml
```
Append the following lines between the <configuration> </configuration> tags
```
<property>
    <name>javax.jdo.option.ConnectionURL</name>
    <value>jdbc:derby:;databaseName=metastore_db;create=true</value>
    <description>
      JDBC connect string for a JDBC metastore.
      To use SSL to encrypt/authenticate the connection, provide database-specific SSL flag in the connection URL.
      For example, jdbc:postgresql://myhost/db?ssl=true for postgres database.
    </description>
  </property>
```

Create a file named jpox.properties and add the following lines to it.

```
javax.jdo.PersistenceManagerFactoryClass =

org.jpox.PersistenceManagerFactoryImpl
org.jpox.autoCreateSchema = false
org.jpox.validateTables = false
org.jpox.validateColumns = false
org.jpox.validateConstraints = false
org.jpox.storeManagerType = rdbms
org.jpox.autoCreateSchema = true
org.jpox.autoStartMechanismMode = checked
org.jpox.transactionIsolation = read_committed
javax.jdo.option.DetachAllOnCommit = true
javax.jdo.option.NontransactionalRead = true
javax.jdo.option.ConnectionDriverName = org.apache.derby.jdbc.ClientDriver
javax.jdo.option.ConnectionURL = jdbc:derby://hadoop1:1527/metastore_db;create = true
javax.jdo.option.ConnectionUserName = APP
javax.jdo.option.ConnectionPassword = mine
```

Set permissions to Hive folder using the following command.
"hduser:hadoop" refers to user and group respectively.

```
hduser@tanya:/usr/local$ sudo chown -R hduser:hadoop apache-hive-2.1.0-bin
```

### Metastore schema initialization
```
hduser@tanya:/usr/local/apache-hive-2.1.0-bin/bin$ schematool -dbType derby -initSchema
SLF4J: Class path contains multiple SLF4J bindings.
SLF4J: Found binding in [jar:file:/usr/local/apache-hive-2.1.0-bin/lib/log4j-slf4j-impl-2.4.1.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: Found binding in [jar:file:/usr/local/hadoop/share/hadoop/common/lib/slf4j-log4j12-1.7.5.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: See http://www.slf4j.org/codes.html#multiple_bindings for an explanation.
SLF4J: Actual binding is of type [org.apache.logging.slf4j.Log4jLoggerFactory]
Metastore connection URL:	 jdbc:derby:;databaseName=metastore_db;create=true
Metastore Connection Driver :	 org.apache.derby.jdbc.EmbeddedDriver
Metastore connection User:	 APP
Starting metastore schema initialization to 2.1.0
Initialization script hive-schema-2.1.0.derby.sql
Initialization script completed
schemaTool completed
```


### Running Hive

```
hduser@tanya:~$ echo $HIVE_HOME
/usr/local/apache-hive-2.1.0-bin

hduser@tanya:~$ $HIVE_HOME/bin/hive
```

### Errors
There can be a couple of errors after launching Hive.
Some of them are listed below

1. Error #1:
```
Exception in thread "main" java.lang.RuntimeException: Couldn't create directory ${system:java.io.tmpdir}/${hive.session.id}_resources
```

Fix : edit hive-site.xml 
```
 <property>
    <name>hive.downloaded.resources.dir</name>
    <!--
    <value>${system:java.io.tmpdir}/${hive.session.id}_resources</value>
    -->
    <value>/home/hduser/hive/tmp/${hive.session.id}_resources</value>
    <description>Temporary local directory for added resources in the remote file system.</description>
  </property>
```

2. Error #2:
```
java.net.URISyntaxException: Relative path in absolute URI: ${system:java.io.tmpdir%7D/$%7Bsystem:user.name%7D
```

Fix : replace ${system:java.io.tmpdir}/${system:user.name} by /tmp/mydir in hive-site.xml
```
<property>
    <name>hive.exec.local.scratchdir</name>
    <!--
    <value>${system:java.io.tmpdir}/${system:user.name}</value>
    -->
    <value>/tmp/mydir</value>
    <description>Local scratch space for Hive jobs</description>
  </property>
```

Start the Hive CLI again
```
hduser@laptop:/usr/local/apache-hive-2.1.0-bin/bin$ hive
SLF4J: Class path contains multiple SLF4J bindings.
SLF4J: Found binding in [jar:file:/usr/local/apache-hive-2.1.0-bin/lib/log4j-slf4j-impl-2.4.1.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: Found binding in [jar:file:/usr/local/hadoop/share/hadoop/common/lib/slf4j-log4j12-1.7.5.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: See http://www.slf4j.org/codes.html#multiple_bindings for an explanation.
SLF4J: Actual binding is of type [org.apache.logging.slf4j.Log4jLoggerFactory]

Logging initialized using configuration in jar:file:/usr/local/apache-hive-2.1.0-bin/lib/hive-common-2.1.0.jar!/hive-log4j2.properties Async: true
Hive-on-MR is deprecated in Hive 2 and may not be available in the future versions. Consider using a different execution engine (i.e. spark, tez) or using Hive 1.X releases.
```
### Some Hive commands : 
```
hive> create database firstDB
OK
Time taken: 0.092 seconds

hive> drop database if exists firstDB CASCADE;
OK
Time taken: 0.099 seconds

hive> show databases;
OK
default
firstDB
Time taken: 0.039 seconds, Fetched: 2 row(s)

hive> create table if not exists firstdb.firstTable (
    > ID BIGINT COMMENT 'unique id',
    > CITY STRING COMMENT 'residing city'
    > );

hive> drop table firstTable;



```






