##  Welcome to the Query Rewrite and Query Statistics section of the ProxySQL Tutorial


This tutorial will take you through a series of problems to help you get a hands on familiarity with the Query Rewrite and Query Statistics tables.

### The Environment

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
proxy-admin
proxy-sql
master
slave
mysqla
mysqlb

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

### Examining query info via the Stats Tables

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
root@0564f5bf969a:~# proxy-admin -e 'show full processlist'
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

mysql_servers enables us to see which hostgroup the reader_hostgroup, 2, maps to. In this case the slave.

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

Last we look at the query rules table and confirm that rule 2 forwards all SELECT requests to the slave. 

```
root@0564f5bf969a:~# proxy-admin -e 'select * from mysql_query_rules'
+---------+--------+--------------+------------+--------+-------------+------------+------------+--------+--------------+-----------------------+----------------------+---------+-----------------+-----------------------+-----------+-----------+---------+---------+-------+----------------+------------------+-----------+-----+-------+---------+
| rule_id | active | username     | schemaname | flagIN | client_addr | proxy_addr | proxy_port | digest | match_digest | match_pattern         | negate_match_pattern | flagOUT | replace_pattern | destination_hostgroup | cache_ttl | reconnect | timeout | retries | delay | mirror_flagOUT | mirror_hostgroup | error_msg | log | apply | comment |
+---------+--------+--------------+------------+--------+-------------+------------+------------+--------+--------------+-----------------------+----------------------+---------+-----------------+-----------------------+-----------+-----------+---------+---------+-------+----------------+------------------+-----------+-----+-------+---------+
| 1       | 1      | plam_rewrite | NULL       | 0      | NULL        | NULL       | NULL       | NULL   | NULL         | ^SELECT .* FOR UPDATE | 0                    | NULL    | NULL            | 1                     | NULL      | NULL      | NULL    | NULL    | NULL  | NULL           | NULL             | NULL      | NULL | 1     | NULL    |
| 2       | 1      | plam_rewrite | NULL       | 0      | NULL        | NULL       | NULL       | NULL   | NULL         | ^SELECT .*            | 0                    | NULL    | NULL            | 2                     | NULL      | NULL      | NULL    | NULL    | NULL  | NULL           | NULL             | NULL      | NULL | 1     | NULL    |
| 3       | 1      | plam_mirror  | NULL       | 0      | NULL        | NULL       | NULL       | NULL   | NULL         | NULL                  | 0                    | NULL    | NULL            | 3                     | NULL      | NULL      | NULL    | NULL    | NULL  | NULL           | 4                | NULL      | NULL | 0     | NULL    |
+---------+--------+--------------+------------+--------+-------------+------------+------------+--------+--------------+-----------------------+----------------------+---------+-----------------+-----------------------+-----------+-----------+---------+---------+-------+----------------+------------------+-----------+-----+-------+---------+

root@0564f5bf969a:~# proxy-admin -e 'select * from mysql_query_rules where rule_id=2\G'
*************************** 1. row ***************************
              rule_id: 2
               active: 1
             username: plam_rewrite
           schemaname: NULL
               flagIN: 0
          client_addr: NULL
           proxy_addr: NULL
           proxy_port: NULL
               digest: NULL
         match_digest: NULL
        match_pattern: ^SELECT .*
 negate_match_pattern: 0
              flagOUT: NULL
      replace_pattern: NULL
destination_hostgroup: 2
            cache_ttl: NULL
            reconnect: NULL
              timeout: NULL
              retries: NULL
                delay: NULL
       mirror_flagOUT: NULL
     mirror_hostgroup: NULL
            error_msg: NULL
                  log: NULL
                apply: 1
              comment: NULL
```

Like MySQL you can use the information from the Stats table to identify and kill the connection via the proxy-admin. Let's kill the query now so we can move on to the next lesson.
```
root@0564f5bf969a:~# proxy-admin  -e 'show processlist' |grep -e plam_rewrite -e SELECT -e 3600 |awk '{print "kill connection " $1 ";"}' |proxy-admin -vvv
--------------
kill connection 927
--------------

Query OK, 0 rows affected (0.00 sec)

Bye
```

### Diving deeper into the Stats Tables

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


In [terminal 1] run the following query and look at the various metrics.

```
root@2608d0f27d75:~# set -e
root@2608d0f27d75:~# while true; do proxy-sql -c -e "SELECT /* Sleeping process */ sleep(5)"; date; sleep .3;done

```

In [terminal 2] run the following commands.
```
root@0564f5bf969a:~# proxy-admin  -e 'show full processlist'
+----------+-----------+--------------+------+------------+----------+-----------+------------+------------+----------+----------+---------+---------+----------------------------------------------------------------+
| ThreadID | SessionID | user         | db   | cli_host   | cli_port | hostgroup | l_srv_host | l_srv_port | srv_host | srv_port | command | time_ms | info                                                           |
+----------+-----------+--------------+------+------------+----------+-----------+------------+------------+----------+----------+---------+---------+----------------------------------------------------------------+
| 3        | 977       | plam_rewrite | plam | 172.18.0.2 | 59874    | 1         | 172.18.0.3 | 39848      | master   | 3306     | Query   | 2066    |
           SELECT /* Sleeping process */ sleep(5)
            |
+----------+-----------+--------------+------+------------+----------+-----------+------------+------------+----------+----------+---------+---------+----------------------------------------------------------------+

You can see that the problem script is running something similar to the query run earlier but for a shorter duration.

Next look at the stats tables.

root@0564f5bf969a:~# proxy-admin -e 'select * from stats_mysql_processlist'
+----------+-----------+--------------+------+------------+----------+-----------+------------+------------+----------+----------+---------+---------+----------------------------------------------------------------+
| ThreadID | SessionID | user         | db   | cli_host   | cli_port | hostgroup | l_srv_host | l_srv_port | srv_host | srv_port | command | time_ms | info                                                           |
+----------+-----------+--------------+------+------------+----------+-----------+------------+------------+----------+----------+---------+---------+----------------------------------------------------------------+
| 2        | 1013      | plam_rewrite | plam | 172.18.0.2 | 60318    | 1         | 172.18.0.3 | 39848      | master   | 3306     | Query   | 300     |
           SELECT /* Sleeping process */ sleep(5)
            |
+----------+-----------+--------------+------+------------+----------+-----------+------------+------------+----------+----------+---------+---------+----------------------------------------------------------------+
```

You can see that stats_mysql_processlist is identical to the "show full processlist" command and can be used alternatively.

Next browse the stats_mysql_connection_pool table. In this case we've wrapped it in a while loop to see the change in activity.
```
root@0564f5bf969a:~# while true; do proxy-admin -e 'select * from stats_mysql_connection_pool'; date;sleep 5;done
+-----------+----------+----------+--------+----------+----------+--------+---------+---------+-----------------+-----------------+------------+
| hostgroup | srv_host | srv_port | status | ConnUsed | ConnFree | ConnOK | ConnERR | Queries | Bytes_data_sent | Bytes_data_recv | Latency_us |
+-----------+----------+----------+--------+----------+----------+--------+---------+---------+-----------------+-----------------+------------+
| 1         | master   | 3306     | ONLINE | 1        | 0        | 1      | 0       | 837     | 51894           | 5016            | 117        |
| 2         | slave    | 3306     | ONLINE | 0        | 0        | 3      | 0       | 7       | 261             | 8219            | 68         |
| 3         | mysqla   | 3306     | ONLINE | 0        | 0        | 0      | 0       | 0       | 0               | 0               | 74         |
| 4         | mysqlb   | 3306     | ONLINE | 0        | 0        | 0      | 0       | 0       | 0               | 0               | 68         |
+-----------+----------+----------+--------+----------+----------+--------+---------+---------+-----------------+-----------------+------------+
Sat Apr 22 20:34:00 UTC 2017
+-----------+----------+----------+--------+----------+----------+--------+---------+---------+-----------------+-----------------+------------+
| hostgroup | srv_host | srv_port | status | ConnUsed | ConnFree | ConnOK | ConnERR | Queries | Bytes_data_sent | Bytes_data_recv | Latency_us |
+-----------+----------+----------+--------+----------+----------+--------+---------+---------+-----------------+-----------------+------------+
| 1         | master   | 3306     | ONLINE | 1        | 0        | 1      | 0       | 838     | 51956           | 5022            | 125        |
| 2         | slave    | 3306     | ONLINE | 0        | 0        | 3      | 0       | 7       | 261             | 8219            | 71         |
| 3         | mysqla   | 3306     | ONLINE | 0        | 0        | 0      | 0       | 0       | 0               | 0               | 80         |
| 4         | mysqlb   | 3306     | ONLINE | 0        | 0        | 0      | 0       | 0       | 0               | 0               | 74         |
+-----------+----------+----------+--------+----------+----------+--------+---------+---------+-----------------+-----------------+------------+
Sat Apr 22 20:34:05 UTC 2017
+-----------+----------+----------+--------+----------+----------+--------+---------+---------+-----------------+-----------------+------------+
| hostgroup | srv_host | srv_port | status | ConnUsed | ConnFree | ConnOK | ConnERR | Queries | Bytes_data_sent | Bytes_data_recv | Latency_us |
+-----------+----------+----------+--------+----------+----------+--------+---------+---------+-----------------+-----------------+------------+
| 1         | master   | 3306     | ONLINE | 0        | 1        | 1      | 0       | 838     | 51956           | 5028            | 124        |
| 2         | slave    | 3306     | ONLINE | 0        | 0        | 3      | 0       | 7       | 261             | 8219            | 69         |
| 3         | mysqla   | 3306     | ONLINE | 0        | 0        | 0      | 0       | 0       | 0               | 0               | 74         |
| 4         | mysqlb   | 3306     | ONLINE | 0        | 0        | 0      | 0       | 0       | 0               | 0               | 73         |
+-----------+----------+----------+--------+----------+----------+--------+---------+---------+-----------------+-----------------+------------+
Sat Apr 22 20:34:10 UTC 2017
```
The above info is valuable in understanding what the proxy is connecting to and what has happened over the past. Repeatedly querying this data can give you an idea of metric changes but it is highly recommended to track these in a tool like Percona Monitoring and Management. It has built in exporters and graphs to present the data in such a way that short and long term trends can be identified rapidly. Looking at varying time windows often help identify changes to production that are the source of the issue.

Another great source of data which is similar to "show global status" in MySQL comes from the stats_mysql_global table.
```
root@0564f5bf969a:~# proxy-admin -e 'select * from stats_mysql_global'
+------------------------------+----------------+
| Variable_Name                | Variable_Value |
+------------------------------+----------------+
| ProxySQL_Uptime              | 25092          |
| Active_Transactions          | 0              |
| Client_Connections_aborted   | 0              |
| Client_Connections_connected | 1              |
| Client_Connections_created   | 981            |
| Server_Connections_aborted   | 0              |
| Server_Connections_connected | 1              |
| Server_Connections_created   | 4              |
| Client_Connections_non_idle  | 1              |
| Queries_backends_bytes_recv  | 14057          |
| Queries_backends_bytes_sent  | 60649          |
| Query_Processor_time_nsec    | 8846652        |
| Backend_query_time_nsec      | 72970693       |
| mysql_backend_buffers_bytes  | 70912          |
| mysql_frontend_buffers_bytes | 65536          |
| mysql_session_internal_bytes | 22200          |
| Com_autocommit               | 975            |
| Com_autocommit_filtered      | 975            |
| Com_commit                   | 0              |
| Com_commit_filtered          | 0              |
| Com_rollback                 | 0              |
| Com_rollback_filtered        | 0              |
| Com_stmt_prepare             | 0              |
| Com_stmt_execute             | 0              |
| Com_stmt_close               | 0              |
| Questions                    | 1962           |
| Slow_queries                 | 975            |
| Servers_table_version        | 6              |
| MySQL_Thread_Workers         | 4              |
| MySQL_Monitor_Workers        | 8              |
| ConnPool_get_conn_immediate  | 0              |
| ConnPool_get_conn_success    | 981            |
| ConnPool_get_conn_failure    | 0              |
| SQLite3_memory_bytes         | 1189792        |
| ConnPool_memory_bytes        | 592            |
| Stmt_Active_Total            | 0              |
| Stmt_Active_Unique           | 0              |
| Stmt_Max_Stmt_id             | 0              |
| Query_Cache_Memory_bytes     | 0              |
| Query_Cache_count_GET        | 0              |
| Query_Cache_count_GET_OK     | 0              |
| Query_Cache_count_SET        | 0              |
| Query_Cache_bytes_IN         | 0              |
| Query_Cache_bytes_OUT        | 0              |
| Query_Cache_Purged           | 0              |
| Query_Cache_Entries          | 0              |
+------------------------------+----------------+

# Consolidated view
root@0564f5bf969a:~# proxy-admin -e "select * from stats_mysql_global" |awk '{if ($2 > 0) print }'
Variable_Name    Variable_Value
ProxySQL_Uptime    26254
Client_Connections_created    1174
Server_Connections_connected    1
Server_Connections_created    4
Queries_backends_bytes_recv    15221
Queries_backends_bytes_sent    72615
Query_Processor_time_nsec    10512368
Backend_query_time_nsec    83897417
mysql_session_internal_bytes    20216
Com_autocommit    1168
Com_autocommit_filtered    1168
Questions    2348
Slow_queries    1169
Servers_table_version    6
MySQL_Thread_Workers    4
MySQL_Monitor_Workers    8
ConnPool_get_conn_success    1174
SQLite3_memory_bytes    1195968
ConnPool_memory_bytes    71768

```

The stats_mysql_query_digest is another helpful table. You may want to consider disabling performance_schema's query digest collection and use this table instead to offload the performance hit on the database to the proxies.

```
root@0564f5bf969a:~# proxy-admin -e 'select * from stats_mysql_query_digest'
+-----------+------------+--------------+--------------------+-----------------------------------+------------+------------+------------+------------+----------+------------+
| hostgroup | schemaname | username     | digest             | digest_text                       | count_star | first_seen | last_seen  | sum_time   | min_time | max_time   |
+-----------+------------+--------------+--------------------+-----------------------------------+------------+------------+------------+------------+----------+------------+
| 2         | plam       | plam_rewrite | 0x65496B34FF40E16A | SELECT sleep(?)                   | 2          | 1492875235 | 1492878944 | 3605000798 | 5000408  | 3600000390 |
| 1         | plam       | plam_rewrite | 0x65496B34FF40E16A | SELECT sleep(?)                   | 899        | 1492870951 | 1492893616 | 4495359403 | 5000261  | 5006198    |
| 1         | plam       | plam_rewrite | 0x2FB86F938EF30630 | set autocommit=?                  | 900        | 1492869983 | 1492893611 | 0          | 0        | 0          |
| 2         | plam       | plam_rewrite | 0x741EE12486A7660A | select count(*) from sakila.actor | 1          | 1492869887 | 1492869887 | 1079       | 1079     | 1079       |
| 2         | plam       | plam_rewrite | 0x93303100C01E1964 | select * from sakila.actor        | 1          | 1492869983 | 1492869983 | 525        | 525      | 525        |
| 1         | plam       | plam_rewrite | 0x226CD90D52A2BA0B | select @@version_comment limit ?  | 6          | 1492869887 | 1492881580 | 0          | 0        | 0          |
+-----------+------------+--------------+--------------------+-----------------------------------+------------+------------+------------+------------+----------+------------+
# Note some delay between second run
root@0564f5bf969a:~# proxy-admin -e 'select * from stats_mysql_query_digest'
+-----------+------------+--------------+--------------------+-----------------------------------+------------+------------+------------+------------+----------+------------+
| hostgroup | schemaname | username     | digest             | digest_text                       | count_star | first_seen | last_seen  | sum_time   | min_time | max_time   |
+-----------+------------+--------------+--------------------+-----------------------------------+------------+------------+------------+------------+----------+------------+
| 2         | plam       | plam_rewrite | 0x65496B34FF40E16A | SELECT sleep(?)                   | 2          | 1492875235 | 1492878944 | 3605000798 | 5000408  | 3600000390 |
| 1         | plam       | plam_rewrite | 0x65496B34FF40E16A | SELECT sleep(?)                   | 924        | 1492870951 | 1492893766 | 4620369312 | 5000261  | 5006198    |
| 1         | plam       | plam_rewrite | 0x2FB86F938EF30630 | set autocommit=?                  | 926        | 1492869983 | 1492893767 | 0          | 0        | 0          |
| 2         | plam       | plam_rewrite | 0x741EE12486A7660A | select count(*) from sakila.actor | 1          | 1492869887 | 1492869887 | 1079       | 1079     | 1079       |
| 2         | plam       | plam_rewrite | 0x93303100C01E1964 | select * from sakila.actor        | 1          | 1492869983 | 1492869983 | 525        | 525      | 525        |
| 1         | plam       | plam_rewrite | 0x226CD90D52A2BA0B | select @@version_comment limit ?  | 6          | 1492869887 | 1492881580 | 0          | 0        | 0          |
+-----------+------------+--------------+--------------------+-----------------------------------+------------+------------+------------+------------+----------+------------+
```

The count_star data above shows that a "SELECT sleep(?)" ran 2 times against hostgroup 2, which is the slave and hundreds of times against hostgroup 1, the master. The second output of the same query shows that count_star continues to increase as well as sum_time.

### Query Rewrite

See the digest and digest_text columns above. Later we will use one to match and then rewrite the queries. This is one of the most powerful features of ProxySQL. ProxySQL uses Google's re2 regex engine. See https://github.com/google/re2/wiki/Syntax for reference.

In [terminal 2] 

First show processlist to get the SQL that you want to rewrite. Then pass the output of the same query to perl.
(See if there is an re2 compliant tool to use instead of perl. Check if re2 is pcre compliant)
```

root@0564f5bf969a:~# proxy-admin -sNe 'select info from stats_mysql_processlist where info like "%Sleeping process%"'
SELECT /* Sleeping process */ sleep(3600)

root@0564f5bf969a:~# proxy-admin -sNe 'select info from stats_mysql_processlist where info like "%Sleeping process%"' | perl -pe 's/(SELECT .*) (sleep\(\d+\))/\1 \2/'
\n           SELECT /* Sleeping process */ sleep(1)\n
```


The above pipeline changes nothing yet, but is meant to show a quick way of testing your query rewrites. In the past I was repeatedly loading rules, checking stats_mysql_query_digest, and other tables. Now I can eliminate the back and forth and check on the command line prior to loading it as a rule. Keep in mind ProxySQL uses a different regex engine than perl. So, you'll still need to validate the rewrite in ProxySQL before loading the rules into memory.

Before actually changing the query note two things that are must haves for query rewrite: Capture Groups and Backreferences. Capture groups capture the text matched by the regex inside them into a numbered group that can be reused with a numbered backreference. The backreference allows you to either omit or rewrite a section of matched text. 

In [terminal 2] run the query again but replace \2 with the "sleep(1)". \2 is a backreference for the text captured with (sleep\(\d+\)). This will reduce the sleep time from 5 to 1. We are doing this to increase the frequency of the query so we can more quickly see the affect on the stats tables.
```
root@0564f5bf969a:~# proxy-admin -sNe 'select info from stats_mysql_processlist where info like "%Sleeping process%"' | perl -pe 's/(SELECT .*) (sleep\(\d+\))/\1 sleep(1)/'
\n           SELECT /* Sleeping process */ sleep(1)\n
```

Now the rewrite needs to be modified slightly, loaded into the proxy, and verified.
```

root@0564f5bf969a:/usr/local/scripts# proxy-admin -e "INSERT INTO mysql_query_rules (rule_id, active, flagIN, match_pattern, replace_pattern) VALUES (101,1,0, '(SELECT .*) (sleep\(\d+\))', '\1 sleep(1)')"

root@0564f5bf969a:~# proxy-admin -e 'select * from mysql_query_rules where rule_id=101\G'
*************************** 1. row ***************************
              rule_id: 101
               active: 1
             username: NULL
           schemaname: NULL
               flagIN: 0
          client_addr: NULL
           proxy_addr: NULL
           proxy_port: NULL
               digest: NULL
         match_digest: NULL
        match_pattern: (SELECT .*) (sleep\(\d+\))
 negate_match_pattern: 0
              flagOUT: NULL
      replace_pattern: \1 sleep(1)
destination_hostgroup: NULL
            cache_ttl: NULL
            reconnect: NULL
              timeout: NULL
              retries: NULL
                delay: NULL
       mirror_flagOUT: NULL
     mirror_hostgroup: NULL
            error_msg: NULL
                  log: NULL
                apply: 0
              comment: NULL

```

The result appears to be what we expected. We know that the query runs every 5s and now every 1s. Check stdout in [terminal 1] to see if the frequency of dates returned has changed.

```
2017-04-23 17:47:06
2017-04-23 17:47:12
2017-04-23 17:47:18
2017-04-23 17:47:24
2017-04-23 17:47:30
2017-04-23 17:47:36
```

Apparently not. Let's check if the query rule is matching as expected.

```
root@0564f5bf969a:~# proxy-admin -e 'select * from stats_mysql_query_rules'
+---------+------+
| rule_id | hits |
+---------+------+
| 1       | 0    |
| 2       | 0    |
| 3       | 0    |
+---------+------+
```

That's interesting. We don't even see rule_id 101, which is the rule we specifically set it to in the insert statement. Let's look at the in memory version of the table called runtime_mysql_query_rules.

```
root@0564f5bf969a:~# proxy-admin -e 'select * from runtime_mysql_query_rules'
+---------+--------+--------------+------------+--------+-------------+------------+------------+--------+--------------+-----------------------+----------------------+---------+-----------------+-----------------------+-----------+-----------+---------+---------+-------+----------------+------------------+-----------+-----+-------+---------+
| rule_id | active | username     | schemaname | flagIN | client_addr | proxy_addr | proxy_port | digest | match_digest | match_pattern         | negate_match_pattern | flagOUT | replace_pattern | destination_hostgroup | cache_ttl | reconnect | timeout | retries | delay | mirror_flagOUT | mirror_hostgroup | error_msg | log | apply | comment |
+---------+--------+--------------+------------+--------+-------------+------------+------------+--------+--------------+-----------------------+----------------------+---------+-----------------+-----------------------+-----------+-----------+---------+---------+-------+----------------+------------------+-----------+-----+-------+---------+
| 1       | 1      | plam_rewrite | NULL       | 0      | NULL        | NULL       | NULL       | NULL   | NULL         | ^SELECT .* FOR UPDATE | 0                    | NULL    | NULL            | 1                     | NULL      | NULL      | NULL    | NULL    | NULL  | NULL           | NULL             | NULL      | NULL | 1     | NULL    |
| 2       | 1      | plam_rewrite | NULL       | 0      | NULL        | NULL       | NULL       | NULL   | NULL         | ^SELECT .*            | 0                    | NULL    | NULL            | 2                     | NULL      | NULL      | NULL    | NULL    | NULL  | NULL           | NULL             | NULL      | NULL | 1     | NULL    |
| 3       | 1      | plam_mirror  | NULL       | 0      | NULL        | NULL       | NULL       | NULL   | NULL         | NULL                  | 0                    | NULL    | NULL            | 3                     | NULL      | NULL      | NULL    | NULL    | NULL  | NULL           | 4                | NULL      | NULL | 0     | NULL    |
+---------+--------+--------------+------------+--------+-------------+------------+------------+--------+--------------+-----------------------+----------------------+---------+-----------------+-----------------------+-----------+-----------+---------+---------+-------+----------------+------------------+-----------+-----+-------+---------+
```

This confirms that the rule hasn't been loaded in memory. The following is a good query to run to quickly see if any rules haven't been loaded into memory. As noted earlier in our talk having the separation between memory and runtime offers the ability to rollback mistakes from disk.

```
root@e3f6d75e0d11:~# proxy-admin -e 'select mysql_query_rules.* from mysql_query_rules left join runtime_mysql_query_rules using (rule_id)  where runtime_mysql_query_rules.rule_id is null\G'
*************************** 1. row ***************************
              rule_id: 101
               active: 1
             username: NULL
           schemaname: NULL
               flagIN: 0
          client_addr: NULL
           proxy_addr: NULL
           proxy_port: NULL
               digest: NULL
         match_digest: NULL
        match_pattern: (SELECT .*) sleep\((\d+)\)
 negate_match_pattern: 0
              flagOUT: NULL
      replace_pattern: \1 sleep(1)
destination_hostgroup: NULL
            cache_ttl: NULL
            reconnect: NULL
              timeout: NULL
              retries: NULL
                delay: NULL
       mirror_flagOUT: NULL
     mirror_hostgroup: NULL
            error_msg: NULL
                  log: NULL
                apply: 0
              comment: NULL
```

Next laod the rules, save to disk and confirm the rule is in runtime.

```
root@0564f5bf969a:~# proxy-admin -e 'LOAD MYSQL QUERY RULES TO RUNTIME'
root@0564f5bf969a:~# proxy-admin -e 'SAVE MYSQL QUERY RULES TO DISK'
root@0564f5bf969a:~# proxy-admin -e 'select * from runtime_mysql_query_rules'
+---------+--------+--------------+------------+--------+-------------+------------+------------+--------+--------------+----------------------------+----------------------+---------+-----------------+-----------------------+-----------+-----------+---------+---------+-------+----------------+------------------+-----------+-----+-------+---------+
| rule_id | active | username     | schemaname | flagIN | client_addr | proxy_addr | proxy_port | digest | match_digest | match_pattern              | negate_match_pattern | flagOUT | replace_pattern | destination_hostgroup | cache_ttl | reconnect | timeout | retries | delay | mirror_flagOUT | mirror_hostgroup | error_msg | log | apply | comment |
+---------+--------+--------------+------------+--------+-------------+------------+------------+--------+--------------+----------------------------+----------------------+---------+-----------------+-----------------------+-----------+-----------+---------+---------+-------+----------------+------------------+-----------+-----+-------+---------+
| 1       | 1      | plam_rewrite | NULL       | 0      | NULL        | NULL       | NULL       | NULL   | NULL         | ^SELECT .* FOR UPDATE      | 0                    | NULL    | NULL            | 1                     | NULL      | NULL      | NULL    | NULL    | NULL  | NULL           | NULL             | NULL      | NULL | 1     | NULL    |
| 2       | 1      | plam_rewrite | NULL       | 0      | NULL        | NULL       | NULL       | NULL   | NULL         | ^SELECT .*                 | 0                    | NULL    | NULL            | 2                     | NULL      | NULL      | NULL    | NULL    | NULL  | NULL           | NULL             | NULL      | NULL | 1     | NULL    |
| 3       | 1      | plam_mirror  | NULL       | 0      | NULL        | NULL       | NULL       | NULL   | NULL         | NULL                       | 0                    | NULL    | NULL            | 3                     | NULL      | NULL      | NULL    | NULL    | NULL  | NULL           | 4                | NULL      | NULL | 0     | NULL    |
| 101     | 1      | NULL         | NULL       | 0      | NULL        | NULL       | NULL       | NULL   | NULL         | (SELECT .*) sleep\((\d+)\) | 0                    | NULL    | \1 sleep(1)     | NULL                  | NULL      | NULL      | NULL    | NULL    | NULL  | NULL           | NULL             | NULL      | NULL | 0     | NULL    |
+---------+--------+--------------+------------+--------+-------------+------------+------------+--------+--------------+----------------------------+----------------------+---------+-----------------+-----------------------+-----------+-----------+---------+---------+-------+----------------+------------------+-----------+-----+-------+---------+
```

Now that we've confirmed the rule is actually loaded let's check the stats

```
root@d84d707d8eb8:~# proxy-admin -e 'select * from stats_mysql_query_rules'
+---------+------+
| rule_id | hits |
+---------+------+
| 1       | 0    |
| 2       | 14   |
| 3       | 0    |
| 101     | 0    |
+---------+------+
```

What do you notice about the output?  It appears that rule 2, the rule used to redirect selects to the slave is preventing our new rule from executing. 



One option we have is to deactivate the rule. We'll try that now.

```

proxy-admin -e 'UPDATE mysql_query_rules SET active = 0 WHERE rule_id = 2'
proxy-admin -e 'LOAD MYSQL QUERY RULES TO RUNTIME'

```

Now lets check the stats

```
root@d84d707d8eb8:~# proxy-admin -e 'select * from stats_mysql_query_rules'
+---------+------+
| rule_id | hits |
+---------+------+
| 1       | 0    |
| 3       | 0    |
| 101     | 1    |
+---------+------+

```

And check ProxySQL's processlist

```
root@d84d707d8eb8:~# proxy-admin -e 'show full processlist'
+----------+-----------+--------------+------+------------+----------+-----------+------------+------------+----------+----------+---------+---------+----------------------------------------+
| ThreadID | SessionID | user         | db   | cli_host   | cli_port | hostgroup | l_srv_host | l_srv_port | srv_host | srv_port | command | time_ms | info                                   |
+----------+-----------+--------------+------+------------+----------+-----------+------------+------------+----------+----------+---------+---------+----------------------------------------+
| 1        | 275       | plam_rewrite | plam | 172.18.0.2 | 35599    | 1         | 172.18.0.3 | 34505      | master   | 3306     | Query   | 648     | SELECT /* Sleeping process */ sleep(1) |
+----------+-----------+--------------+------+------------+----------+-----------+------------+------------+----------+----------+---------+---------+----------------------------------------+

```

Ok we can see that the rule is working as expected. But let's see if we can re-activate the rule to redirect queries to the slave as well as rewrite our select statement.


First activate query rule 2 and confirm it is being used.
```
proxy-admin -e 'UPDATE mysql_query_rules SET active = 1 WHERE rule_id = 2'
proxy-admin -e 'LOAD MYSQL QUERY RULES TO RUNTIME'

root@d84d707d8eb8:~# proxy-admin -e 'select * from stats_mysql_query_rules'
+---------+------+
| rule_id | hits |
+---------+------+
| 1       | 0    |
| 2       | 1    |
| 3       | 0    |
| 101     | 0    |
+---------+------+

```

So we can see the redirect query is being used again. Next, we're doing to create a relationship between query 2 and query 101, our query to reduce sleep time. First we need
to build the relationship. We do this with the flagOUT field for query 2. We'll use the number 22. On query 101 we'll need to set its flagIN field to 22 as well. This establishes the relationship between the 2 queries. As you can see the order of execution is based on the value in rule_id, the lower number is executed first. One more item of note is the apply field. This must be set to 1 on the last rule to be executed.

```
# Update Rule 2
proxy-admin -e 'UPDATE mysql_query_rules SET flagOUT = 22, apply = 0 WHERE rule_id = 2'

# Update Rule 101
proxy-admin -e 'UPDATE mysql_query_rules SET flagIN = 22, apply = 1 WHERE rule_id = 101'

# Load to runtime
proxy-admin -e 'LOAD MYSQL QUERY RULES TO RUNTIME'

```

Now let's confirm everything is working

```
root@d84d707d8eb8:~# proxy-admin -e 'select * from stats_mysql_query_rules'
+---------+------+
| rule_id | hits |
+---------+------+
| 1       | 0    |
| 2       | 31   |
| 3       | 0    |
| 101     | 31   |
+---------+------+

```

Let's look at both processlists for proxy and slave to confirm redirection and rewrite are happening.

```
root@d84d707d8eb8:~# proxy-admin -e 'show processlist'
+-----------+--------------+------+-----------+---------+---------+----------------------------------------+
| SessionID | user         | db   | hostgroup | command | time_ms | info                                   |
+-----------+--------------+------+-----------+---------+---------+----------------------------------------+
| 674       | plam_rewrite | plam | 2         | Query   | 908     | SELECT /* Sleeping process */ sleep(1) |
+-----------+--------------+------+-----------+---------+---------+----------------------------------------+

root@d84d707d8eb8:~# slave -e 'show processlist'
+------+--------------+------------------+------+---------+------+--------------------------------------------------------+----------------------------------------+-----------+---------------+
| Id   | User         | Host             | db   | Command | Time | State                                                  | Info                                   | Rows_sent | Rows_examined |
+------+--------------+------------------+------+---------+------+--------------------------------------------------------+----------------------------------------+-----------+---------------+
|    6 | system user  |                  | NULL | Connect | 2272 | Waiting for master to send event                       | NULL                                   |         0 |             0 |
|    7 | system user  |                  | NULL | Connect | 2255 | Slave has read all relay log; waiting for more updates | NULL                                   |         0 |             0 |
|    9 | proxysql     | 172.18.0.3:47891 | NULL | Sleep   |    1 |                                                        | NULL                                   |         0 |             0 |
|  129 | plam_rewrite | 172.18.0.3:48381 | plam | Query   |    0 | User sleep                                             | SELECT /* Sleeping process */ sleep(1) |         0 |             0 |
| 1138 | root         | 172.18.0.2:38133 | NULL | Query   |    0 | starting                                               | show processlist                       |         0 |             0 |
+------+--------------+------------------+------+---------+------+--------------------------------------------------------+----------------------------------------+-----------+---------------+

```

Everything looks good.

Last, for fun let's rewrite the query and break it, will cause the script in [terminal 1] to exit.

In [terminal 2]
```
proxy-admin -e "DELETE FROM mysql_query_rules WHERE rule_id=101"

proxy-admin -e "INSERT INTO mysql_query_rules (rule_id, active, flagIN, apply, match_pattern, replace_pattern) VALUES (101,1,22,1, '(SELECT .*) (sleep\(\d+\))', '\1 XXXXX(1)')"

proxy-admin -e 'LOAD MYSQL QUERY RULES TO RUNTIME'

```

Confirm exit in [terminal 1]
```
Mon Apr 24 18:37:27 UTC 2017
+----------+
| sleep(5) |
+----------+
|        0 |
+----------+
Mon Apr 24 18:37:32 UTC 2017
+----------+
| sleep(5) |
+----------+
|        0 |
+----------+
Mon Apr 24 18:37:37 UTC 2017
ERROR 1305 (42000) at line 1: FUNCTION plam.XXXXX does not exist
ubuntu@ip-172-30-0-137:~/proxysql-tutorial$
```
