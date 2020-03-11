## 1- When would you use HBase?

?? random read and write??
* HBase is used in cases where we need random read and write operations. It can perform a number of operations per second on a large data sets
* Hbase provide strong data consistency
* It can handle very large tables with billions of rows and millions of columns on top of commodity hardware cluster

## 2- What is the use of get() method?

It is used to read the data from the table

## 3- Define the difference between Hive and Hbase?

Apache Hive is a data warehouse infrastructure built on top of Hadoop. It helps in querying data stored in HDFS for analysis using Hive Query Language(HQL), which is a SQL-like language, that gets translated into MapReduce jobs. Hive performs batch processing on Hadoop.

Apache Hbase is NoSQL key/value store which runs on top of HDFS. Unlike Hive, Hbase operations run in real-time on its database rather than MapReduce jobs. HBase partitions the tables, and the tables are further splitted into column families.

Hive is an SQL-like engine that runs MapReduce jobs, and HBase is a NoSQL key/value database of Hadoop.

## 4- Explain the data model of HBase

HBase comprises of:

* Set of tables
* Each table consists of column families and rows
* Rowkey acts as a Primary key in HBase
* Any access to HBase tables uses this Primary Key
* Each column qualifier present in HBase denotes attributes corresponding to the object which resides in the cell

## 5- What is decorating Filters?

It is useful to modify or extend the behaviour of a filter to gain additional control over the returned data. It includes SkipFilter and WhileMatchFilter

## 6- What is RegionServer?

**

## 7- What are the data manipulation commands on HBase?

* **put** - Puts a cell value at a specified column in a specified row in a particular table
* **get** - Fetches the contents of a row or a cell
* **delete** - Deletes a cell value in a table
* **deleteall** - Deletes all the cells in a given row
* **scan** - Scans and returns the table data
* **count** - Counts and returns the number of rows in a table
* **truncate** - Disables, drops, and recreates a specified table

## 8- Which code is used to open a connection in HBase?

HbaseConfiguration.create()

You need to pass the configuration parameters to the cluster.

## 9- What is the use of truncate command?

It is used to disable, drop and recreate the specified tables

## 10- What happens when you issue a delete command in HBase?

Once you issue a delete command in HBase for a cell, column or column family, it is not deleted instantly. A tombstone marker is inserted. Tombstone is a specified data, which is stored along with standard data. This tombstone hides all the deleted data.

The actual data is deleted at the time of major compaction. In Major compaction, HBase merges and recommits the smaller HFile of a region to a new HFile. In this process, the same column families are placed together in the new HFile. It drops deleted and expired cell in this process. All the results from scan and get filters the deleted cells.

## 11- What are the different tombstone markers in HBase?

There are three types of tombstone markers in HBase:

* Version Marker: Marks only one version of a column for deletion
* Column Marker: Marks the whole column (i.e all version) for deletion
* Family Marker: Marks the whole column family (i.e. all the columns in the column family) for deletion

## 12- HBase blocksize is configured on which level?

The blocksize is configured per column family and the default value is 64KB. This value can be changed as per requirements

## 13- What is HBase Fsck?

It is a tool for checking for region consistency and table integrity problems and repairing a corrupted HBase. It works in two basic modes - a read-only inconsistency identifying mode and a multi-phase read-write repair mode.

## 14- Define catalog tables in HBase?

Catalog tables are used to maintain the metadata information

## 15- Define compaction in HBase?

Hbase combines HFiles to reduce the storage and reduce the number of disk seeks needed for a read. This process is called compaction. Compaction chooses some HFile from a region and combines them. There are two types of compactions:

* **Minor Compaction**: HBase automatically picks smaller HFiles and recommits them to bigger HFiles
* **Major Compaction** In Major compaction, Hbase merges and recommits the smaller HFile of a region to a new HFile

**Sources**
* https://www.edureka.co/blog/interview-questions/hbase-interview-questions/

############################### Below very poor answers to good questions... better ignore

## 1- What is Hbase?

Hbase is a column-oriented database management system which runs on top of HDFS. Hbase is not a relational data store and it does not support structured query language like SQL.

In Hbase, a master node regulates the cluster and region servers to store portions of the tables and operates the work on the data.

## 2- Explain why to use Hbase?

* High capacity storage system
* Distributed design to cater large tables
* Column-Oriented Stores
* Horizontally Scalable
* High performance & Availability
* Base goal of Hbase is millions of columns, thousands of versions and billions of rows

## 3- Mention what are the key components of Hbase?

* **Zookeeper**: It does the coordination work between client and Hbase Master
* **Hbase Master**: Hbase Master monitors the Region Server
* **RegionServer**: RegionServer monitors the Region
* **Region**: It contains in memory data store(MemStore) and Hfile
* **Catalog Tables**: Catalog tables consist of ROOT and META

## 4- Explain what does Hbase consists of?

* Hbase consists of a set of tables
* Each table contains rows and columns like traditional database
* Each table must contain an element defined as a Primary Key
* Hbase column denotes an attribute of an object

## 5- Mention how many operational commands in Hbase?

Operational command in Hbases is about five types

* Get
* Put
* Delete
* Scan
* Increment

## 6- Explain what is WAL and Hlog in Hbase
WAL stands for Write Ahead Log. It records all the changes occur in data. It is a standard sequence file by Hadoop and it stores HLogkey's. These keys consist of a sequential number as well as actual data and are used to replay not yet persisted data after a server crash. So, in case of server failure, WAL works as a life-line and retrieves the lost data's.

## 7- When should you use Hbase?

* **Data size is huge**: When you have tons and millions of records to operate
* **Complete Redesign**: When you are moving RDBMS to Hbase, you consider it as a complete re-design then mere just changing the ports.
* **SQL-Less commands**: You have several features like transactions; inner joins, type columns, etc
* **Infrastructure Investment**: You need to have enough cluster for Hbase to be really useful

## 8- In Hbase what is column families and what are their advantages?

Column families are the base storage mechanism in HBase. A HBase table is comprised of one or more column families,  each of which is stored in a separate set of regionfiles sharing a common key.

To express it in terms of an RDBMS, a column family is roughly analogous to a RDBMS table with the rowkey as a clustered primary key index. A HBase table would then be a view which does a full outer join on a set of RDBMS tables which all share the same primary key (thus having a 1:1 relationship). In this analogy, HBase region files map to pages in an RDBMS.

## 9- Explain what is the rowkey?

Rowkey is defined by the application. As the combined key is prefixed by the rowkey, it enables the application to define the desired sort order. It also allows logical grouping of cells and make sure that all cells with the same rowkey are co-located on the same server.

## 10- How will you design or modify a schema in HBase programatically?

HBase schema can be created or updated using the Apache HBase shell or using the Admin JAVA API. Basically modifying the Schema means include a new Column Family. Before applying the modifications it is required to disable the table first.

## 11- What are the filters are available in Apache HBase?

* **ColumnPrefixFilter**: takes a single argument, a column prefix. It returns only those key-values present in a column that starts with the specified column prefix.

* **TimestampsFilter**: takes a list of timestamps. It returns those key-values whose timestamps match any of the specified timestamps.

* **PageFilter**: takes one argument, a page size. It returns page size, number of rows from the table.

* **MultipleColumnPrefixFilter**: takes a list of column prefixes. It returns key-values that are present in a column that starts with any of the specified column prefixes.

* **ColumnPaginationFilter**: takes two arguments, a limit and an offset. It returns limit number of columns after offset number of columns. It does this for all the rows.

* **SingleColumnValueFilter**: takes a column family, a qualifier, a comparison operator and a comparator. If the specified column is not found, all the columns of that row will be emitted. If the column is found and the comparison with the comparator returns true, all the columns of the row will be emitted.

* **RowFilter**: takes a comparison operator and a comparator. It compares each row key with the comparator using the comparison operator and if the comparison returns true, it returns all the key-values in that row.

* **QualifierFilter**: takes a comparison operator and a comparator. It compares each qualifier name with the comparator using the comparison operator and if the comparison returns true, it returns all the key-values in that column.

* **ColumnRangeFilter**: takes either minColumn, maxColumn, or both. Returns only those keys with columns that are between minColumn and maxColumn. It also takes two boolean variables to indicate whether to include the minColumn and maxColumn or not. If you don’t want to set the minColumn or the maxColumn, you can pass in an empty argument.

* **ValueFilter**: takes a comparison operator and a comparator. It compares each value with the comparator using the compare operator and if the comparison returns true, it returns that key-value.

* **PrefixFilter**: takes a single argument, a prefix of a row key. It returns only those key-values present in a row that start with the specified row prefix.

* **SingleColumnValueExcludeFilter**: takes the same arguments and behaves same as SingleColumnValueFilter. However, if the column is found and the condition passes, all the columns of the row will be omitted except for the tested column value.

* **ColumnCountGetFilter**: takes one argument, a limit. It returns the first limit number of columns in the table.

* **InclusiveStopFilter**: takes one argument, a row key on which to stop scanning. It returns all key-values present in rows up to and including the specified row.

* **DependentColumnFilter**: takes two arguments required arguments, a family and a qualifier. It tries to locate this column in each row and returns all key-values in that row that have the same timestamp.

* **FirstKeyOnlyFilter**: takes no arguments. Returns the key portion of the first key-value pair.

* **KeyOnlyFilter**: takes no arguments. Returns the key portion of each key-value pair.

* **FamilyFilter**: takes a comparison operator and comparator. It compares each family name with the comparator using the comparison operator and if the comparison returns true, it returns all the key-values in that family.

* **CustomFilter**: You can create a custom filter by implementing the Filter class.

## 12- How do we back up a HBase cluster?

There are two broad strategies for performing HBase backups:

**Full Shutdown Backup**

Some environments can tolerate a periodic full shutdown of their HBase cluster, for example, if it is being used as a back-end process and not serving front-end webpages.

* **Stop HBase**: Stop the HBase services first.

* **Distcp**: Distcp could be used to either copy the contents of the HBase directory in HDFS to either the same cluster in another directory, or to a different cluster.

* **Restore**: The backup of the HBase directory from HDFS is copied onto the ‘real’ HBase directory via distcp. The act of copying these files, creates new HDFS metadata, which is why a restore of the NameNode edits from the time of the HBase backup isn’t required for this kind of restore, because it’s a restore (via distcp) of a specific HDFS directory (i.e., the HBase part) not the entire HDFS file-system.

**Live Cluster Backup**

The environments which cannot handle downtime uses Live Cluster Backup.

* **CopyTable**: Copy table utility could either be used to copy data from one table to another on the same cluster, or to copy data to another table on another cluster.
* **Export**: Export approach dumps the content of a table to HDFS on the same cluster.

## 13- How HBase Handles the write failure?

Failures are common in large distributed systems, and HBase is no exception.

If the server hosting a MemStore that has not yet been flushed crashes. The data that was in memory, but not yet persisted, is lost. HBase safeguards against that by writing to the WAL before the write completes. 

Every server that’s part of the HBase cluster keeps a WAL to record changes as they happen. The WAL is a file on the underlying file system. A write isn’t considered successful until the new WAL entry is successfully written. This guarantee makes HBase as durable as the file system backing it. Most of the time, HBase is backed by the Hadoop Distributed Filesystem (HDFS). If HBase goes down, the data that were not yet flushed from the MemStore to the HFile can be recovered by replaying the WAL.

## 14- While reading data from HBase, from which three places data will be reconciled before returning the value?

The read process will go through the following process sequentially:

* For reading the data, the scanner first looks for the Row cell in Block cache. Here all the recently read key value pairs are stored.

* If Scanner fails to find the required result, it moves to the MemStore, as we know this is the write cache memory. There, it searches for the most recently written files, which has not been dumped yet in HFile.

* At last, it will use bloom filters and block cache to load the data from the HFile. 

## 15- Can you explain data versioning?

In addition to being a schema-less database, HBase is also versioned.

Every time you perform an operation on a cell, HBase implicitly stores a new version. Creating, modifying and deleting a cell are all treated identically, they are all new versions. **When a cell exceeds the maximum number of versions, the extra records are dropped during the major compaction.**

Instead of deleting an entire cell, you can operate on a specific version within that cell. Values within a cell are versioned and it is identified by the timestamp. If a version is not mentioned, then the current timestamp is used to retrieve the version. The default number of cell version is three.




**Sources**


##################

Some extras about HBase:

 Introduction:

HBase is open-source distributed, column-based database used to store the data in tabular form. It is built on top of Hadoop. It is a distributed data store that can scale horizontally to 1,000s of commodity servers and petabytes of indexed storage.

Tables are automatically partitioned horizontally by Hbase into regions. A region is denoted by the table it belongs to, its first row, inclusive and last row, exclusive.

Initially, a table comprises of single region, but the size of the region grows after it crosses a configurable size threshold, it splits at a row boundary into new regions of approximately equal size. As the table grows the number of its regions grows, Regions are the units that get distributed over on hbase cluster.

Region servers also manages the region splits informing the Hbase masters about the new daughter regions for it to manage the offlining of parent region.


♦ Implementation:

HBase master node is orchestrating a cluster of one or more regionserver slaves. It is responsible for bootstrapping a virgin install, for assigning regions to registered regionservers and for recovering regionserver failures. Regionserver slave nodes are listed in the HBase conf/regionservers file. Cluster site-specific configuration is made in the HBase conf/hbase-site.xml and conf/hbase-env.sh files.

♦ Benefits of HBase :

HBase provides distributed storage to the user.
HBase provides high scalability
Hbase provides high availability
High performance
♦ Drawbacks of HBase :

We can’t use join operators in HBase
Scans and queries can select a subset of available columns, perhaps by using a wildcard.
Limited atomicity and transaction support.
HBase supports multiple batched mutations of single rows only.
Data is unstructured and untyped.
Hbase can’t be accessed or manipulated via SQL
♦ Why use Hbase :

HBase is a open source distributed database.
It has a good community and promise for the future.
It is developed on top of Hadoop and has good integration for the Hadoop platform, if you are using Hadoop already.
It has a Cascading connector.
♦ Why use HBase over RDBMS:

No real index are required in HBase
HBase supports automatic partitioning
HBase can scale linearly and automatically as new nodes are being add into it.
HBase support commodity hardware. It means that we can add local hardware for increasing the memory for data storage.
HBase is highly fault tolerant.
HBase supports batch processing. It can run multiple processes at once.
♦ Basic components of HBase :

HMaster : This component of HBase is responsible for Region assignment, DDL (create, delete tables) operations .
Region servers: It serves data for read and write operation. To access data client communicate with HBase Region Servers directly.
Zookeeper : It maintains the state of cluster and provide server failure notification.

♦ Region Server Components :

WAL : It stands for Write Ahead Log which is a file on distributed file system. The WAL is used to store new data that hasn’t yet been stored to permanent storage. It is used in case of failure as recovery.
BlockCache: It is the read cache which stores frequently read data in memory.
MemStore : It is the write cache . It stores new data which has not yet been written to disk.
Hfiles : It stores the rows as sorted Key-values on disk

♦ The .META Table:

This .META table is an HBase table that keeps a list of all regions in the system.

– Key: table,region start key(stu001),region id

– Values: RegionServer

prwatech, stu001,region_id


♦ HBase Read:

This is what happens the first time a client reads or writes to

HBase:

get ‘prwatech’, ‘stu001’ ==> Client interacts Region Server

The client gets the Region server that hosts the META table from Zookeeper. The client will query the .META server to get the region server corresponding to the row key it wants to access. The client caches this information along with the .META table location.
It will get the Row from the corresponding Region Server. For future reads, the client uses the cache to retrieve the .META location and previously read row keys. Over time, it does not need to query the .META table, unless there is a miss because a region has moved; then it will re-query and update the cache.

♦ HBase Write:

When the client issues a Put request

Write the data to the write-ahead log (WAL), Edits are appended to the end of the WAL file that is stored on disk.
Then it is placed in the MemStore and the put request acknowledgment returns to the client.
♦ HBase Region Flush :

When the MemStore accumulates enough data, the entire sorted set is written to a new HFile in HDFS. This is a sequential write. It is very fast, as it avoids moving the disk drive head. There is one MemStore per CF per region; when one is full, they all flush. It also saves the last

written sequence number so the system knows what was persisted so far.

♦ HBase Read Merge :

There may be many HFiles per MemStore, which means for a read, multiple files may have to be examined, which can affect the performance. This is called read amplification. HBase will automatically pick some smaller HFiles and rewrite them into fewer bigger Hfiles. This process is called minor compaction. Minor compaction reduces the number of storage files by rewriting smaller files into fewer but larger ones, performing a merge sort.

