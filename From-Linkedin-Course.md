[TODO] There is a big introduction part which should be moved to somwhere else, since it is not purely Hbase[TODO]

### HDFS
* Distribute data among different nodes in the cluster
* Schemaless, data do not have a schema defined, it is just files
* Since data is spread among the cluster it is fault tolerant
* Storage only, no analytics

### MapReduce
This paradigm mostly consist on finding where the pieces of data live in the cluster and what are the operation to be executed on them
* Data Processing
* Batch oriented (To one single file yu need to open the entire table/entire file)

### Hadoop limitations
* Unstructured data, we can not get a specific
* No random access, if we want to pick up a little fragment of data we will need to bring so much more
* Batch oriented (slow)
* No transaction support

### Hbase: Hadoop Database
* Columns do have a data type
* Fast, isolates fine grains of data
* Random access
* Allows CRUD operations (create new document, Read it, Update it, delete it)

### CAP Theorem
* **Consistency** -> Every read to our database receives the most recent data or an error. Support read time application like sales transactions
* **Availability** -> Every request receives a non error respond, however it may not contain the most recent data.
* **Partition-Tolerance** -> System will continue to operate despite an arbitrary number of messages dropped in the network between nodes in the Hbase cluster

**<u>Examples</u>**
* Consistency-Availability: SQL Server, ORacle, MySQL
* Availabilty-Partition Tolerance: Cassandra, CouchDB
* Consistency-Partition Tolerance: Hbase, MongoDB

### Common Architectures
**Key-Value**<br>
Reduces the structure down to just 2 columns. In one column you have the key, which identifies the row, and the the value (can be 1 item or array of items)

**Document Store**<br>
We can have a JSON file replicated among different nodes. Like in HDFS

**Graph Database**<br>

img

In the example we have 3 different nodes with different types. We have two of person type (blue) and one group type (orange). Neo4j is a popular graph db useful in search engines and social networks. Identify related elements given a search query.

**Column Families**<br>
Every row has a Key, and columns are group together in what is know as column families. Hbase




