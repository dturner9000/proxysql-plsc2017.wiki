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


The topology that we are primarily interested in is 

```
proxy-sql -> master
     \         |
      \        |
       \       V
        \ -> slave
```

Let's see how a connection from the proxy to the master and slave looks via the mysql client aliases.

In terminal 1 execute a long running select using the proxy sql client. 

``` 
proxy-sql -c -e 'SELECT /* Sleeping process */ sleep(3600)'
```

In terminal 2 take a look at the processlist via the proxy. This requires the proxy-admin connection.
```
root@0564f5bf969a:~# proxy-admin -e 'show processlist'
+-----------+--------------+------+-----------+---------+---------+-------------------------------------------+
| SessionID | user         | db   | hostgroup | command | time_ms | info                                      |
+-----------+--------------+------+-----------+---------+---------+-------------------------------------------+
| 871       | plam_rewrite | plam | 2         | Query   | 172703  | SELECT /* Sleeping process */ sleep(3600) |
+-----------+--------------+------+-----------+---------+---------+-------------------------------------------+
```

What do you notice about the output? We can see that the user is plam_rewrite, the current db is plam, the duration of the query via time_ms, and the query itself.

Next, look at the processlist output for the master
```
root@0564f5bf969a:~# master -e 'show processlist'
+------+--------------+------------------+------+-------------+------+---------------------------------------------------------------+------------------+-----------+---------------+
| Id   | User         | Host             | db   | Command     | Time | State                                                         | Info             | Rows_sent | Rows_examined |
+------+--------------+------------------+------+-------------+------+---------------------------------------------------------------+------------------+-----------+---------------+
|    5 | repl         | 172.18.0.7:54067 | NULL | Binlog Dump | 7298 | Master has sent all binlog to slave; waiting for more updates | NULL             |         0 |             0 |
|   14 | proxysql     | 172.18.0.3:36017 | NULL | Sleep       |    1 |                                                               | NULL             |         0 |             0 |
|  968 | plam_rewrite | 172.18.0.3:39848 | plam | Sleep       |    3 |                                                               | NULL             |         0 |             0 |
| 1196 | proxysql     | 172.18.0.3:40835 | NULL | Sleep       |    1 |                                                               | NULL             |         1 |          1080 |
| 3661 | root         | 172.18.0.2:51622 | NULL | Query       |    0 | starting                                                      | show processlist |         0 |             0 |
+------+--------------+------------------+------+-------------+------+---------------------------------------------------------------+------------------+-----------+---------------+```

Where is your query? Why aren't you seeing the query on the master. 

Try checking the slave
```
root@0564f5bf969a:~# slave -e 'show processlist'

```
So proxysql has redirected the query to the slave. Why?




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













