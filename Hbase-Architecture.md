Physically, HBase is composed of three types of servers in a master-slave type of architecture. 

* **Region Servers**: Serve data for reads and writes. When accessing data, clients communicate with HBase Region Servers directly. 

* **HBase Master**: Region assignment, DDL (create/delete tables) operations are handled by the HBase Master process. 

* **Zookeeper**: It is part of HDFS, maintains a live cluster state.

Besides these three main components, Hbase also has DataNodes and NameNodes:

* **DataNode** stores the data that the Region Server is managing. All HBase data is stored in HDFS files. Region Servers are collocated with the HDFS DataNodes, which enable data locality for the data served by the Region Servers (relocating the data close to where it is needed). HBase data is local when it is written, but when a region is moved, it is not local until compaction.

* **NameNode** maintains metadata information for all the physical data blocks that comprise the files.

<img src="/ignacio-alorre/HBase/blob/master/_Images/HbaseArch1.png" alt="HbaseArch1" width="400"/>


### Regions

HBase Tables are divided horizontally (by row key range) into ```Regions```. A ```Region``` contains all rows in the table between the ```Region’s``` start key and end key. ```Regions``` are assigned to the nodes in the cluster. This nodes are named called ```Region Servers``` and serve data for reads and writes. A ```Region Server``` can serve about 1,000 regions.

<img src="/ignacio-alorre/HBase/blob/master/_Images/HbaseArch2.png" alt="HbaseArch2" width="400"/>

### HBase HMaster

Region assignment, DDL (create, delete tables) operations are handled by the HBase Master.

* A master is responsible for coordinating the ```Region Servers```

    * Assigning regions on startup , re-assigning regions for recovery or load balancing
    * Monitoring all ```Region Server``` instances in the cluster (listens for notifications from zookeeper)

* Admin functions

    * Interface for creating, deleting and updating tables








Source: 
* https://mapr.com/blog/in-depth-look-hbase-architecture/
* https://www.janbasktraining.com/blog/hbase-architecture-main-server-components/
