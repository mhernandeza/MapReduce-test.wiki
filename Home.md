#Welcome to the MapReduce-test wiki!

Here you will learn a bit more about Hadoop concepts, and how to work with Hadoop as a Java developer. The Apache Software Foundation has developed multiple tools that can be used in confluence with Hadoop. This wiki will solely focus on using the Hadoop Distributed File System and the developing, in Java, of MapReduce jobs. It will also describe the experience of trying out those Java implementations with the Hortonworks Sandbox. 

### A general look into Apache Hadoop

**Apache Hadoop** is a framework that can be used to process *large datasets* in a *distributed* manner. It follows the basic principle of "dividing and conquering". Unlike other systems, Hadoop distributes the data and the computing jobs around separate nodes within a unique cluster to allow for faster processing of data (Some other setups separate the data and then gather it to build the contained database, which can overload networks due to vast data transferring). 

Hadoop achieves efficient storage and processing of large datasets thanks to two main components:

1. **Hadoop Distributed File System (HDFS)** which allows distributed storage of data.
2. **MapReduce** algorithm which enables fast processing of that data.

When your application produces so much data that it cannot be stored on a single machine, Hadoop uses multiple machines to store small blocks of data. These machines are always connected and form what is known as a cluster. Within a Hadoop cluster, every single machine used is known as a node. The platform maintains the cluster in an optimal condition so that the data can be *stored* in a *safe* way and *processed* in an *efficient* way, saving the developer from a lot of complex tasks. 

A couple of things should stand out from this last statement. Maintaining a safe storage of data includes always making sure the data is available, even in the case of hardware failure (which is more common than any developer would wish for). This issue is solved by the framework by replicating the data across multiple nodes within the cluster. In the case of a node outage, the data will be located elsewhere, therefore, they will be accessible during the node outage. What is more, in case the node never recovers, the data is not lost.

However, replicating information becomes an obstacle for data processing since mistakes can be made when trying to make sure the data is only processed once. This brings into light the importance of implementing the MapReduce algorithm in a proper manner. Even though the framework takes care of it, it is valuable that programmers understand the need for this solution since it gives a great insight into Hadoop's inner workings. 

Overall, Hadoop is a good solution for applications that need to store and process big batches of data on a regular basis. Of course, it is not the only solution for this kind of scenario, but it is an enterprise-ready, open source option that is worth knowing of. Furthermore, and as it was already mentioned, this software is part of the Apache Software Foundation. Therefore, multiple open source tools have been developed to work in coordination with Hadoop. These tools might be of great value for the people processing the data, the people maintaining the data storage structure or the people maintaining the processing algorithms (that would probably be you).

### Are you interested in learning more?
- [Setting up a single node Hadoop cluster using the Hortonworks Sandbox.][1]
- [Interacting with the HDFS via the console and the Hortonworks Sandbox dashboard.][2]
- [Developing your own Java implementation of a MapReduce job and running it using the Hortonworks Sandbox.][3]

[1]: https://github.com/mhernandeza/MapReduce-test/wiki/Developing-environment-setup
[2]: https://github.com/mhernandeza/MapReduce-test/wiki/HDFS
[3]: https://github.com/mhernandeza/MapReduce-test/wiki/MapReduce