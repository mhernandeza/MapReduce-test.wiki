# Using the HDFS

If you decided to read the different information sources I outlined on the home page of this wiki, you might already know what the HDFS is. Nevertheless, let us recap a bit on what it is and how it works since the theory behind it is one of the two core concepts that make Hadoop. 

The **Hadoop Distributed File System (HDFS)** is the way in which Hadoop stores data, distributing it across different machines. One of the reasons it has gained popularity is the fact that it is designed for low-cost hardware. For the same reason, it is highly fault-tolerant, always assuming hardware failure is the norm and taking care of it by replicating the information stored in every machine to two additional servers. It is designed to store large data sets and to move computations around, instead of data. This means that whenever you run a program to process the data stored in the HDFS, the compacted program will be distributed to the nodes and then the result from each node is combined to obtain the general dataset result. This process is discussed on the wiki page that explains [MapReduce][1]. 

Overall, a regular Hadoop cluster will then be formed by multiple servers with at least three drives each, and every server containing only part of the entire dataset. 

### Interacting with the HDFS

Now to the practical stuff. I already mentioned there are two ways to store data into and get data from the HDFS when working with the Hortonworks Sandbox: 

#### 1. Via the Files View provided by Ambari. 

Start your VM and launch the Dashboard provided by Hortonworks on any browser you like to use. Go to the **Files View** (http://127.0.0.1:8080/#/main/views/FILES/1.0.0/AUTO_FILES_INSTANCE). As you can see this is a simple UI that lets you create, delete, upload and download files or folders. It is useful to look at this right now so that you get a basic understanding of how the files are distributed right now in the HDFS and so that you know what to expect running the shell commands later on.

#### 2. Via shell commands.

In order to run these commands you need to connect your local machine terminal to the root user on the VM running `ssh root@127.0.0.1 -p 2222`.

Once you are connected you will be able to explore the files contained on the HDFS, send files from or to you local storage of your VM and so on. The shell commands that work with the HDFS are similar to the ones used on the UNIX terminal. Here's a [list][2] of useful commands that can be run to interact with the HDFS. To run the commands you can either use `hadoop fs <args>` or `hdfs dfs <args>`. For example, if you want to see whatever is contained in the directory *users* you would run either of these commands:

- `hadoop fs -ls /user/`

- `hdfs dfs -ls /user/`  

I also recommend [this][3] tutorial to go through the most useful/common shell commands to work with the HDFS.

[1]:https://github.com/mhernandeza/MapReduce-test/wiki/MapReduce
[2]:https://hadoop.apache.org/docs/r2.7.1/hadoop-project-dist/hadoop-common/FileSystemShell.html
[3]:http://hortonworks.com/hadoop-tutorial/using-commandline-manage-files-hdfs/