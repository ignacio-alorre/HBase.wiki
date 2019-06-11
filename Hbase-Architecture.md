Physically, HBase is composed of three types of servers in a master-slave type of architecture. 

* **Region Servers**: Serve data for reads and writes. When accessing data, clients communicate with HBase Region Servers directly. 

* **HBase Master**: Region assignment, DDL (create/delete tables) operations are handled by the HBase Master process. 

* **Zookeeper**: It is part of HDFS, maintains a live cluster state.

Besides these three main components, Hbase also has DataNodes and NameNodes:

* **DataNode** stores the data that the Region Server is managing. All HBase data is stored in HDFS files. Region Servers are collocated with the HDFS DataNodes, which enable data locality for the data served by the Region Servers (relocating the data close to where it is needed). HBase data is local when it is written, but when a region is moved, it is not local until compaction.

* **NameNode** maintains metadata information for all the physical data blocks that comprise the files.

<img src="/ignacio-alorre/HBase/blob/master/_Images/HbaseArch1.png" alt="HbaseArch1" width="600"/>


### Regions

HBase Tables are divided horizontally (by row key range) into ```Regions```. A ```Region``` contains all rows in the table between the ```Region’s``` start key and end key. ```Regions``` are assigned to the nodes in the cluster. This nodes are named called ```Region Servers``` and serve data for reads and writes. A ```Region Server``` can serve about 1,000 regions.

<img src="/ignacio-alorre/HBase/blob/master/_Images/HbaseArch2.png" alt="HbaseArch2" width="600"/>

### HBase HMaster

A master is responsible for:

* Coordinating the ```Region Servers```

    * Assigning regions on startup , re-assigning regions for recovery or load balancing
    * Monitoring all ```Region Server``` instances in the cluster (listens for notifications from zookeeper)

* Admin functions

    * Interface for creating, deleting and updating tables

<img src="/ignacio-alorre/HBase/blob/master/_Images/HbaseArch3.png" alt="HbaseArch3" width="600"/>

### ZooKeeper: The Coordinator

HBase uses ```ZooKeeper``` as a distributed coordination service to maintain server state in the cluster. The ```Zookeeper``` keeps track of which servers are alive and available, and provides server failure notification. ```Zookeeper``` uses consensus to guarantee common shared state.

<img src="/ignacio-alorre/HBase/blob/master/_Images/HbaseArch4.png" alt="HbaseArch4" width="600"/>


### How the Components Work Together

Zookeeper is used to coordinate and share state information among members of a distributed system. ```Region Servers``` and the active ```HMaster``` connect through a session with the ```ZooKeeper```. The ```ZooKeeper``` maintains ephemeral nodes for active sessions via heartbeats.

<img src="/ignacio-alorre/HBase/blob/master/_Images/HbaseArch5.png" alt="HbaseArch5" width="600"/>

Each ```Region Server``` creates an ephemeral node. 
The ```HMaster``` monitors these nodes to discover available ```Region Servers```, and look for failures in these nodes.
The ```Zookeeper``` determines which HMaster is active, and ensures the rest remains inactive. The active ```HMaster``` sends heartbeats to ```Zookeeper```. Meanwhile the inactive ```HMaster``` keep listening, awaiting for a notification that the active ```HMaster``` failed, in which case will replace it as the new active ```HMaster```.

If a ```Region Server``` or the active ```HMaster``` fails to send a heartbeat, the session is expired and the corresponding ephemeral node is deleted. Listeners for updates will be notified of the deleted nodes. The active ```HMaster``` listens for ```Region Servers```, and will recover ```Region Servers``` from failures. 

Source: 
* https://mapr.com/blog/in-depth-look-hbase-architecture/
* https://www.janbasktraining.com/blog/hbase-architecture-main-server-components/
