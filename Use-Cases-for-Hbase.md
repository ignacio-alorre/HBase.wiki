
**Handling content** of the application is expected to vary often in a big volume and with high speed. Some examples are Twitter, Facebook, Blogging...

**Handling incremental data**: In several use cases, trickled data is added to a data store for further usages, such as analytics, processing, and serving. HBase is used for storage in all such cases. For example, Open Time Series Database (OpenTSDB) uses HBase for data storage and metrics generation. The counters feature is used by Facebook for counting and storing the “likes” for a particular page/image/post.

---

H Base is being widely used by corporations for its high throughput and low input/output latency. H Base cannot work as a replacement for the SQL database but it is perfectly possible to have an SQL layer on top of H Base to integrate it with the various business intelligence and analytics tools.

----

HBase is a column-oriented NoSQL solution well-suited for use cases where improved flexibility, great performance, big data and horizontal scaling are the common themes/requirements. HBase is a CP system which guarantees consistency of data, but is not highly available like AP systems.
