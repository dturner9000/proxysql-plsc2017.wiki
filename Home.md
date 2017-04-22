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













