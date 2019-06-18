As a NoSQL DB, HBase offers lot of good functionalities, but it is still not a ‘Fit for All’ solution. Following are some of the key areas to be considered before finalizing HBase for your application.

### Data volume
The volume of data is the most common point to be considered. You should have peta bytes of data to be processed in a distributed environment. Otherwise, for a small amount of data, it will be stored and processed in a single node, keeping other nodes idle. So, it will be a misuse of technology framework.**Note: Check this, it may be possible to distribute somehow the tasks without the need of peta bytes**

### Application Types
HBase is **not suitable for transactional applications**, large volume MapReduce jobs, relational analytics, etc. It is **suitable** when you have a **variable schema with slightly different rows**. Also when you are going for a **key dependent access to your stored data**.

### Hardware environment
HBase runs on top of HDFS. And HDFS works efficiently with a large number of nodes (minimum 5). So, if you have good hardware support, then HBase can be a good selection.

### No requirement of relational features
Your application should not have any requirement for RDBMS features like transaction, triggers, complex query, complex joins etc. If you can build your application without these features, then go for HBase.

### Quick access to data
If you need a random and real time access to your data, then HBase is a suitable candidate. It is also a perfect fit for storing large tables with multi structured data. It gives ‘flashback’ support to queries, which makes it more suitable for fetching data in a particular instance of time.

### Some use cases

* Mozilla: Mozilla generally store all crash data in HBase
* Facebook: Facebook uses HBase storage to store real-time messages.
* Twitter: Twitter uses HBase to provide a distributed, read/write backup of all the transactional tables in Twitter's production backend

Apart from the above points, HBase is also suitable when you need fault tolerant, fast and usable data management in a non-relational environment.

**Handling incremental data**: In several use cases, trickled data is added to a data store for further usages, such as analytics, processing, and serving. HBase is used for storage in all such cases. For example, Open Time Series Database (OpenTSDB) uses HBase for data storage and metrics generation. The counters feature is used by Facebook for counting and storing the “likes” for a particular page/image/post.

/////////

Other version of use cases:

HBase is a column-oriented NoSQL solution well-suited for use cases where improved flexibility, great performance, big data and horizontal scaling are the common themes/requirements. HBase is a CP system which guarantees consistency of data, but is not highly available like AP systems.

HBase is not a RDBMS replacement(No SQL, No joins).

Most of the times, you tend to consider HBase when your application meets one or more of the conditions below:

* 1. **Variable schema** where each row's content is different.
* 2. Most of the times, data is keyed off the row key.
* 3. **Data is large** enough that it gets harder/difficult to scale/shard using other traditional technologies. 
* 4. **Keep up with heavy loads**.

///////////

HBase primarily excels at handling multiple (scale of millions) writes/second

Use Hbase in cases where you deal with huge volumes of messages / records which you may need it soon / later for querying / scanning.

Also Hbase is natively distributed, Horizontally scalable, based on HDFS (high throughput and Highly Available Hadoop FileSystem) and handles Requests Online ( unlike batch).

/////////

Hadoop uses distributed file system i.e  HDFS for storing bigdata. But there are certain Limitations of HDFS and Inorder to overcome these limitations, NoSQL databases such as HBase,Cassandra and Mongodb came into existence.

Like all other FileSystems, HDFS  provides us storage, but in a fault tolerant manner with high throughput and lower risk of data loss(because of the replication).But, being a File System , HDFS lacks random read and write access. This is where HBase comes into picture. It’s a distributed, scalable, big data store, modelled after Google’s BigTable. It stores data as key/value pairs.Several other databases can also be used to solve the issue of Random Access we describe them as Hadoop Random Access Databases.

*************
Notes:
HDFS -> Distributed File System
NoSQL Data Base -> HBase
*************

#################################################################
Things to add somewhere:

H Base is being widely used by corporations for its high throughput and low input/output latency. H Base cannot work as a replacement for the SQL database but it is perfectly possible to have an SQL layer on top of H Base to integrate it with the various business intelligence and analytics tools.

HBase is a column-oriented NoSQL solution well-suited for use cases where improved flexibility, great performance, big data and horizontal scaling are the common themes/requirements. HBase is a CP system which guarantees consistency of data, but is not highly available like AP systems.


Apache HBase is suitable for use cases where you need real time and random read/write access to huge volumes of data. As HBase runs on top of HDFS, the performance is also dependent on the hardware support. We need to provide sufficient number of nodes (minimum 5) to get a better performance.

#################################################################

Sources: 
https://blog.eduonix.com/bigdata-and-hadoop/use-hbase-nosql-db/
