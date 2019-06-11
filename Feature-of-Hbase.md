# Hbase features

What are the features of Hbase NoSQL DB?
Apache HBase is a column oriented database which supports dynamic database schema. It mainly runs on top of the HDFS and supports MapReduce jobs. HBase also supports other high level languages for data processing.
Let us have a look at the different features of HBase:.

Scalability: HBase supports scalability in both linear and modular form
Sharding: HBase supports automatic sharding of tables. It is also configurable.
Distributed storage: HBase supports distributed storage like HDFS
Consistency: It supports consistent read and write operations
Failover support: HBase supports automatic failover
API support: HBase supports Java APIs so clients can access it easily
MapReduce support: HBase supports MapReduce for parallel processing of large volume of data
Back up support: HBase supports back up of Hadoop MapReduce jobs in HBase tables
Real time processing: It supports block cache and Bloom filters. So, real time query processing is easy

Apart from the above major features, HBase also supports REST-ful web services, jruby-based shell, Ganglia and JMX. So, HBase has a very strong presence in the NoSQL database world.

Is HBase a replacement of HDFS?
HBase is a NoSQL database and it works on top of HDFS, resulting in people to sometimes think that HBase is a replacement or a substitute for HDFS. But, they are fundamentally different. HDFS is a distributed storage, which spans across multiple commodity hardware. It is the Hadoop file system and works as a generic storage for any type of Hadoop application. But HBase is a non-relational database which uses HDFS as storage for keeping its data. It can be compared with any relational database and its storage in normal/local file system. So, we can conclude that HBase is not a replacement but they work together and complement each other.

How doesHBase work?
HBase scales in a linear way, so all the tables should have a primary key. All the key spaces are distributed into sequential blocks and these blocks are allotted to regions. Now, these regions are controlled by RegionServers to distribute the load uniformly in a clustered environment. HBase supports automatic data sharding, so manual intervention is not required.

After deploying HBase, Zookeeper and HMaster servers are configured to provide cluster topology information to the HBase clients. Client applications connect to these utilities and get the lists of RegionServers, regions and key ranges information. It helps the client to know the exact data position and connect to the RegionServer directly. RegionServers also provide caching (by using memstore) support for the frequently accessed rows. It helps improve the performance.

What are supporting services?
If we are convinced to select HBase as the NoSQL data base for our application, then we must remember the requirement of supporting services as well. Only HBase implementation will not complete the picture. The most important supporting service is the coordination service in the distributed environment. Zookeeper is the best coordination utility used with the HBase. The other important service part is the networking area. Network services like NTP and DNS should be in place to help smooth synchronization among different nodes. HBase is distributed in a clustered environment, so it should be properly networked with coordination services. NTP (Network Time Protocol) is a network protocol for synchronizing clock timings between different connected systems. As HBase is distributed among nodes, the clock synchronization is very important while referring to each other. The DNS (Domain Name System) along with NTP ensures smooth and efficient functioning of HBase.

So, we can understand that monitoring is the most important service while deploying HBase. Each and every node should be monitored for CPU usage, latency, I/O activities and bandwidth.