### HBase First Read or Write

There is a special HBase Catalog table called the ```META Table```, which holds the location of the regions in the cluster. ```ZooKeeper``` keeps the location of the ```META Table```.

This is what happens the first time a client reads or writes to HBase:

    1- The client gets the ```Region Server``` that hosts the ```META Table``` from ```ZooKeeper```.
    2- The client will query the ```META Table``` to get the ```Region Server``` corresponding to the row key he wants to 
       access. The client retrieves this information along with the ```META Table``` location.
    3- It will get the Row from the corresponding ```Region Server```.

For **future reads**, the client uses the **cache** to retrieve the **META Table** location and previously read row keys. Over time, it **doesn't** need to **query** the **META Table**, **unless** there is a **miss** due to a **region** has been **moved**; then it will re-query and update the cache.

<img src="/ignacio-alorre/HBase/blob/master/_Images/rwArch1.png" alt="rwArch1" width="800"/>

### HBase Meta Table

* This ```META Table``` is an HBase table that keeps a list of all regions in the system.
* The ```META Table``` is like a b tree.
* The ```META Table``` structure is as follows:

   - Key: region start key,region id
   - Values: ```Region Server```

<img src="/ignacio-alorre/HBase/blob/master/_Images/rwArch2.png" alt="rwArch2" width="800"/>




