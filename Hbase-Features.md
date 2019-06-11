### What are the features of Hbase NoSQL DB?

Below discussed are some main HBase features, let’s discuss them:

### Consistency

Access to row data is atomic and includes any number of columns being read or written to. There is no further guarantee or transactional feature that spans multiple rows or across tables. The atomic access is a factor to this architecture being strictly consistent, as each concurrent reader and writer can make safe assumptions about the state of a row.

When data is updated it is first written to a commit log, called a write-ahead log (WAL) in HBase, and then stored in the (sorted by RowId) in-memory memstore. Once the data in memory has exceeded a given maximum value, it is flushed as an HFile to disk. After the flush, the commit logs can be discarded up to the last unflushed modification. Thus a lock is needed only to protect the row in RAM.

We can use this HBase feature for high-speed requirements because it offers consistent reads and writes. 

ii. Atomic Read and Write

During one read or write process, all other processes are prevented from performing any read or write operations this is what we call Atomic read and write. So, HBase offers atomic read and write, on a row level. 

iii. Sharding

In order to reduce I/O time and overhead, HBase offers automatic and manual splitting of regions into smaller subregions, as soon as it reaches a threshold size. 

iv. High Availability

Moreover, it offers LAN and WAN which supports failover and recovery. Basically, there is a master server, at the core, which handles monitoring the region servers as well as all metadata for the cluster.

Let’s revise HBase Security

v. Client API

Through Java APIs, it also offers programmatic access.

vi. Scalability

In both linear and modular form, HBase supports scalability. In addition, we can say it is linearly scalable.

vii. Hadoop/HDFS integration

HBase can run on top of other file systems as well as like Hadoop/HDFS integration.

viii. Distributed storage

This feature of HBase supports distributed storage such as HDFS.

ix. Data Replication

HBase supports data replication across clusters.

x. Failover Support and Load Sharing

By using multiple block allocation and replications, HDFS is internally distributed and automatically recovered and HBase runs on top of HDFS, hence HBase is automatically recovered. Also using RegionServer replication, this failover is facilitated.

Have a look at HBase Shell Commands

xi. API Support

Because of Java APIs support in HBase, clients can access it easily.

xii. MapReduce Support

For parallel processing of large volume of data, HBase supports MapReduce.

xiii. Backup Support

In HBase “Backup support” means it supports back-up of Hadoop MapReduce jobs in HBase tables.

xiv. Sorted Row Keys

It is possible to build an optimized request Since searching is done on the range of rows, and HBase stores row keys in lexicographical orders, hence, by using these sorted row keys and timestamp we can build an optimized request.

xv. Real-time Processing

In order to perform real-time query processing, HBase supports block cache and Bloom filters.

Do you know about HBase Operations

xvi. Faster Lookups

While it comes to faster lookups, HBase internally uses Hash tables and offers random access, as well as it stores the data in indexed HDFS files.

xvii. Type of Data

For both semi-structured as well as structured data, HBase supports well.

xviii. Schema-less

There is no concept of fixed columns schema in HBase because it is schema-less. Hence, it defines only column families.

xix. High Throughput

Due to high security and easy management characteristics of HBase, it offers unprecedented high write throughput.

xx. Easy to use Java API for Client Access

While it comes to programmatic access,  HBase offers easy usage Java API.

xxi. Thrift gateway and a REST-ful Web services

For non-Java front-ends, HBase supports Thrift and REST API.

Let’s test how much you know about HBase

So, this was all about HBase Features. Hope you like our explanation.


###################
Maybe this can enrich

Apart from the above major features, HBase also supports REST-ful web services, jruby-based shell, Ganglia and JMX. So, HBase has a very strong presence in the NoSQL database world.

Is HBase a replacement of HDFS?
HBase is a NoSQL database and it works on top of HDFS, resulting in people to sometimes think that HBase is a replacement or a substitute for HDFS. But, they are fundamentally different. HDFS is a distributed storage, which spans across multiple commodity hardware. It is the Hadoop file system and works as a generic storage for any type of Hadoop application. But HBase is a non-relational database which uses HDFS as storage for keeping its data. It can be compared with any relational database and its storage in normal/local file system. So, we can conclude that HBase is not a replacement but they work together and complement each other.

How doesHBase work?
HBase scales in a linear way, so all the tables should have a primary key. All the key spaces are distributed into sequential blocks and these blocks are allotted to regions. Now, these regions are controlled by RegionServers to distribute the load uniformly in a clustered environment. HBase supports automatic data sharding, so manual intervention is not required.

After deploying HBase, Zookeeper and HMaster servers are configured to provide cluster topology information to the HBase clients. Client applications connect to these utilities and get the lists of RegionServers, regions and key ranges information. It helps the client to know the exact data position and connect to the RegionServer directly. RegionServers also provide caching (by using memstore) support for the frequently accessed rows. It helps improve the performance.

What are supporting services?
If we are convinced to select HBase as the NoSQL data base for our application, then we must remember the requirement of supporting services as well. Only HBase implementation will not complete the picture. The most important supporting service is the coordination service in the distributed environment. Zookeeper is the best coordination utility used with the HBase. The other important service part is the networking area. Network services like NTP and DNS should be in place to help smooth synchronization among different nodes. HBase is distributed in a clustered environment, so it should be properly networked with coordination services. NTP (Network Time Protocol) is a network protocol for synchronizing clock timings between different connected systems. As HBase is distributed among nodes, the clock synchronization is very important while referring to each other. The DNS (Domain Name System) along with NTP ensures smooth and efficient functioning of HBase.

So, we can understand that monitoring is the most important service while deploying HBase. Each and every node should be monitored for CPU usage, latency, I/O activities and bandwidth.

####################

To enrich 2:

Apache HBase is a column oriented database which supports dynamic database schema. It mainly runs on top of the HDFS and supports MapReduce jobs. HBase also supports other high level languages for data processing. Some of it's main features are:

* **Scalability**: HBase supports scalability in both linear and modular form

* **Sharding**: HBase supports automatic sharding of tables. It is also configurable.

* **Distributed storage**: HBase supports distributed storage like HDFS

* **Consistency**: It supports consistent read and write operations

* **Failover support**: HBase supports automatic failover

* **API support**: HBase supports Java APIs so clients can access it easily

* **MapReduce support**: HBase supports MapReduce for parallel processing of large volume of data

* **Back up support**: HBase supports back up of Hadoop MapReduce jobs in HBase tables

* **Real time processing**: It supports block cache and Bloom filters. So, real time query processing is easy


Sources:
* https://blog.eduonix.com/bigdata-and-hadoop/use-hbase-nosql-db/
* https://data-flair.training/blogs/features-of-hbase/