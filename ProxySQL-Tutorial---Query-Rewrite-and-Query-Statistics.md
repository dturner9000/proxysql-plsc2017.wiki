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

In [terminal 1] let's get familiar with the environment. Run the hostlist command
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

  - proxy-admin: admin interface to proxysql
  - proxy-sql: SQL client/app interface to proxysql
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

In [terminal 1] execute a long running select using the proxy sql client. 

``` 
proxy-sql -c -e 'SELECT /* Sleeping process */ sleep(3600)'
```

In [terminal 2] take a look at the processlist via the proxy. This requires the proxy-admin connection.
```
root@0564f5bf969a:~# proxy-admin -e 'show processlist'
+-----------+--------------+------+-----------+---------+---------+-------------------------------------------+
| SessionID | user         | db   | hostgroup | command | time_ms | info                                      |
+-----------+--------------+------+-----------+---------+---------+-------------------------------------------+
| 927       | plam_rewrite | plam | 2         | Query   | 14752   | SELECT /* Sleeping process */ sleep(3600) |
+-----------+--------------+------+-----------+---------+---------+-------------------------------------------+
```

What do you notice about the output? We can see that the user is plam_rewrite, the current db is plam, the duration of the query via time_ms, and the query itself.

Next, look at the processlist output for the master
```
root@0564f5bf969a:~# master -e 'show processlist'
+------+--------------+------------------+------+-------------+-------+---------------------------------------------------------------+------------------+-----------+---------------+
| Id   | User         | Host             | db   | Command     | Time  | State                                                         | Info             | Rows_sent | Rows_examined |
+------+--------------+------------------+------+-------------+-------+---------------------------------------------------------------+------------------+-----------+---------------+
|    5 | repl         | 172.18.0.7:54067 | NULL | Binlog Dump | 12576 | Master has sent all binlog to slave; waiting for more updates | NULL             |         0 |             0 |
|   14 | proxysql     | 172.18.0.3:36017 | NULL | Sleep       |     1 |                                                               | NULL             |         0 |             0 |
|  968 | plam_rewrite | 172.18.0.3:39848 | plam | Sleep       |    11 |                                                               | NULL             |         0 |             0 |
| 1196 | proxysql     | 172.18.0.3:40835 | NULL | Sleep       |     1 |                                                               | NULL             |         1 |          1080 |
| 6301 | root         | 172.18.0.2:34007 | NULL | Query       |     0 | starting                                                      | show processlist |         0 |             0 |
+------+--------------+------------------+------+-------------+-------+---------------------------------------------------------------+------------------+-----------+---------------+
```

Where is your query? Why aren't you seeing the query on the master. 

Try checking the slave
```
root@0564f5bf969a:~# slave -e 'show processlist'
+------+--------------+------------------+------+---------+-------+--------------------------------------------------------+-------------------------------------------+-----------+---------------+
| Id   | User         | Host             | db   | Command | Time  | State                                                  | Info                                      | Rows_sent | Rows_examined |
+------+--------------+------------------+------+---------+-------+--------------------------------------------------------+-------------------------------------------+-----------+---------------+
|    6 | system user  |                  | NULL | Connect | 12584 | Waiting for master to send event                       | NULL                                      |         0 |             0 |
|    7 | system user  |                  | NULL | Connect | 12569 | Slave has read all relay log; waiting for more updates | NULL                                      |         0 |             0 |
|    8 | proxysql     | 172.18.0.3:36738 | NULL | Sleep   |     1 |                                                        | NULL                                      |         0 |             0 |
| 6285 | plam_rewrite | 172.18.0.3:34516 | plam | Query   |    31 | User sleep                                             | SELECT /* Sleeping process */ sleep(3600) |         0 |             0 |
| 6301 | root         | 172.18.0.2:59248 | NULL | Query   |     0 | starting                                               | show processlist                          |         0 |             0 |
+------+--------------+------------------+------+---------+-------+--------------------------------------------------------+-------------------------------------------+-----------+---------------+
```

So proxysql has redirected the query to the slave. Why?

ProxySQL offers more details with "show full processlist". Take a look. 
IMPORTANT: Update this with same info as above since it was queried at a later time.
```
root@0564f5bf969a:~# mysql -u admin -padmin -h proxysql -P6032  -e 'show full processlist'
Warning: Using a password on the command line interface can be insecure.
+----------+-----------+--------------+------+------------+----------+-----------+------------+------------+----------+----------+---------+---------+-------------------------------------------+
| ThreadID | SessionID | user         | db   | cli_host   | cli_port | hostgroup | l_srv_host | l_srv_port | srv_host | srv_port | command | time_ms | info                                      |
+----------+-----------+--------------+------+------------+----------+-----------+------------+------------+----------+----------+---------+---------+-------------------------------------------+
| 0        | 927       | plam_rewrite | plam | 172.18.0.2 | 37683    | 2         | 172.18.0.3 | 34516      | slave    | 3306     | Query   | 47339   | SELECT /* Sleeping process */ sleep(3600) |
+----------+-----------+--------------+------+------------+----------+-----------+------------+------------+----------+----------+---------+---------+-------------------------------------------+
```

The additional information is very useful. Not only do we see the srv_host being connected to but the hostgroup. Now why is the slave being connected to?

We can find the answer via ProxySQL's main tables

```
root@0564f5bf969a:~# proxy-admin -e 'show tables'
+--------------------------------------+
| tables                               |
+--------------------------------------+
| global_variables                     |
| mysql_collations                     |
| mysql_query_rules                    |
| mysql_replication_hostgroups         |
| mysql_servers                        |
| mysql_users                          |
| runtime_global_variables             |
| runtime_mysql_query_rules            |
| runtime_mysql_replication_hostgroups |
| runtime_mysql_servers                |
| runtime_mysql_users                  |
| runtime_scheduler                    |
| scheduler                            |
+--------------------------------------+
```

Mysql_replication_hostgroups looks promising. 

```
root@0564f5bf969a:~# proxy-admin -e 'select * from mysql_replication_hostgroups'
+------------------+------------------+---------+
| writer_hostgroup | reader_hostgroup | comment |
+------------------+------------------+---------+
| 1                | 2                |         |
+------------------+------------------+---------+
```

mysql_servers looks promising as well.

```
root@0564f5bf969a:~# proxy-admin -e 'select * from mysql_servers'
+--------------+----------+------+--------+--------+-------------+-----------------+---------------------+---------+----------------+---------+
| hostgroup_id | hostname | port | status | weight | compression | max_connections | max_replication_lag | use_ssl | max_latency_ms | comment |
+--------------+----------+------+--------+--------+-------------+-----------------+---------------------+---------+----------------+---------+
| 1            | master   | 3306 | ONLINE | 1      | 0           | 1000            | 0                   | 0       | 0              |         |
| 2            | slave    | 3306 | ONLINE | 1      | 0           | 1000            | 0                   | 0       | 0              |         |
| 3            | mysqla   | 3306 | ONLINE | 1      | 0           | 1000            | 0                   | 0       | 0              |         |
| 4            | mysqlb   | 3306 | ONLINE | 1      | 0           | 1000            | 0                   | 0       | 0              |         |
+--------------+----------+------+--------+--------+-------------+-----------------+---------------------+---------+----------------+---------+

```

Go ahead and kill the query via the proxy-admin connection
```
root@0564f5bf969a:~# proxy-admin  -e 'show processlist' |grep -e plam_rewrite -e SELECT -e 3600 |awk '{print "kill connection " $1 ";"}' |proxy-admin -vvv
--------------
kill connection 927
--------------

Query OK, 0 rows affected (0.00 sec)

Bye
```

Now that we have gotten more comfortable with the topology and the tools let's look at the stats tables.

```
root@0564f5bf969a:~# proxy-admin -e 'show tables from stats'
+--------------------------------+
| tables                         |
+--------------------------------+
| global_variables               |
| stats_mysql_commands_counters  |
| stats_mysql_connection_pool    |
| stats_mysql_global             |
| stats_mysql_processlist        |
| stats_mysql_query_digest       |
| stats_mysql_query_digest_reset |
| stats_mysql_query_rules        |
+--------------------------------+
```

Rather than read off the list of tables, columns, and their definitions we will look at queries and their impact on the statistics. This will not only give you a better idea of what's available but hands on experience.


In [terminal 1] kick of the problem1.py script and look at the various metrics.

```
problem1.py
```

In [terminal 2] run the following commands
```
root@0564f5bf969a:~# proxy-admin  -e 'show full processlist'
+----------+-----------+--------------+------+------------+----------+-----------+------------+------------+----------+----------+---------+---------+----------------------------------------------------------------+
| ThreadID | SessionID | user         | db   | cli_host   | cli_port | hostgroup | l_srv_host | l_srv_port | srv_host | srv_port | command | time_ms | info                                                           |
+----------+-----------+--------------+------+------------+----------+-----------+------------+------------+----------+----------+---------+---------+----------------------------------------------------------------+
| 0        | 947       | plam_rewrite | plam | 172.18.0.2 | 59508    | 1         | 172.18.0.3 | 39848      | master   | 3306     | Query   | 4442    |
           SELECT /* Sleeping process */ sleep(5)
            |
+----------+-----------+--------------+------+------------+----------+-----------+------------+------------+----------+----------+---------+---------+----------------------------------------------------------------+













