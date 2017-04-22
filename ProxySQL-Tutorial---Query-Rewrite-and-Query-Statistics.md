##  Welcome to the Query Rewrite and Query Statistics section of the ProxySQL Tutorial


This tutorial will take you through a series of problems to help you get a hands on familiarity with the Query Rewrite and Query Statistics tables.


Log into your host and run the run_proxy.sh script
```
ssh <hostname>
cd proxysql-tutorial
./run_proxy.sh
```

Open at least 2 terminals and log into the mgr container in each. These are where you will run the problem scripts, troubleshoot the problem, and run the solution scripts.
```
docker exec -it mgr bash
```

In the first terminal let's get familiar with the environment. Run the hostlist command
```
root@0564f5bf969a:~# hostlist
master
mysqla
mysqlb
proxy-admin
proxy-sql
slave

```
The above command lists all of the ProxySQL and MySQL containers we will use in the tutorial. They are actually aliases for mysql client connections to the corresponding container. Note: proxy-admin and proxy-sql share the same container, proxysql, but have different levels of access. See below.

  - proxy-admin: admin interface for proxysql
  - proxy-sql: SQL client interface of proxysql
  - master: Master container for the rewrite and failover demonstrations
  - slave: Slave container for the rewrite and failover demonstrations
  - mysqla: MySQL 5.6 container for the mirror demonstration
  - mysqlb: MySQL 5.7 container for the mirror demonstration"


The topology that we are primarily be interested in is 

```
proxysql [ Includes admin and client interface ] -> master
                                            \         |
                                             \        |
                                              \       V
                                               \ -> slave
```

First master
``` 
master -e 'show processlist'
```

Next slave
```
slave -e 'show slave status\G'
```

Now let's try the proxysql admin container
```
proxy-admin -e 'show processlist'

```




### Problem and Solution Section

In terminal 1 run the problem1.py script
```
problem1.py
```

In the second terminal list our hosts. 
```
hostlist
```

The above are actually aliases the use the mysql client to connect to the coresponding databases. Try them out. Show processlist on the master database
```
master -e 'show processlist'
```

Do the same on the admin proxy container
```
proxy-admin -e 'show processlist'
```













