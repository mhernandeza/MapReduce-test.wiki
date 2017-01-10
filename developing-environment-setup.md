# Setting up your Hadoop developing environment.

How can you start learning Hadoop? (ask [Quora][1]?) Of course, the answer to this question varies greatly depending on your own learning preferences. In this page, I will outline the diverse resources I found useful to start learning Hadoop. Ultimately, I do describe the hands-on experience into more detail, simply because that was the approach I followed. 

### Before we begin, though... 

I know, I just mentioned I prefer the hands-on experience, but I do recommend learning about the main Hadoop concepts, and making sure you get an overall idea of what Hadoop is, how it works, and its main components, before you start developing any sort of code. Here are some things that might be helpful in fulfilling this purpose:

- **Read Tom White's "*Hadoop: The definitive guide.*", even if it is only the introductory chapters.** Although it may take you a long time to get the full on detail about Hadoop from this book, reading the initial chapters gives you a good background as to why and how this framework was developed. You might begin to understand the type of cases where it is a viable solution, and you will begin to familiarise yourself with the most used Hadoop concepts. 

- **Look for Hadoop videos on YouTube or any other video platform you might prefer, but do not try to follow coding tutorials just yet.** In my experience, short ( 5 to 10 minutes ) videos explaining the main concepts of how something works, do the trick every time I am trying to learn new concepts. Even if you think a lot of the resources are outdated remember, Hadoop was first released in 2007 and its foundations have not changed since.

- **Go through the Apache Hadoop [documentation][2] and [wiki][3], or documentation from different companies that have built Hadoop distribution platforms such as [Cloudera][4], [MapR][5], or [Hortonworks][6].** All of these organisations contain very valuable resources for training users that wish to use Hadoop and hence, do the job at explaining how it works and its core concepts.

Finally, once you feel comfortable with your understanding of the framework, go ahead, get your computer ready for some development.

[1]:https://www.quora.com/How-should-I-start-learning-Hadoop
[2]:http://hadoop.apache.org/
[3]:https://wiki.apache.org/hadoop/
[4]:http://www.cloudera.com/training/library.html
[5]:https://www.mapr.com/products/apache-hadoop
[6]:http://hortonworks.com/apache/hadoop/
***

### Environment setup options.

If you decided to go through the documentation provided by Apache Hadoop you might have seen how to download Hadoop and maybe even came across a tutorial about how to setup your own single node cluster. For sure, setting up a local single node Hadoop cluster can be a valuable learning experience, but it is also a cumbersome job that may take a lot of time from actually developing. If what you want is a quick start into Hadoop development this would not be my personal recommendation, although once you are familiar with interacting with the platform you might want to try this [experience][7] in order to learn about all the quirks Hadoop has. 

On the other hand, if you went through the documentation provided by the different Hadoop distribution platforms you might have learned a couple of things. First, all of these companies provide tutorials for you to learn Hadoop, which is great. And they also provide readily configured virtual machines (VMs) that you can easily run to start interacting with Hadoop, which is the perfect solution for our goal. From all the available distributions I decided to work with Hortonworks Sandbox because it is fully open source, providing multiple tools to work with Hadoop for free. 

#### Setting up the Hortonwork Sandbox

Before you begin following this path it is important that your computer fulfils all the requirements needed for the Sandbox to work. You can check those out [here][8]. In summary, you will need:

1. VirtualBox, at least version 4.2. (You can download it from [here][9]).
2. A **64-bit** machine with a **multi-core** CPU. (For Mac OS X check that [here][10] based on your processor.)
3. At least **8 GB of RAM**.

Download the Sandbox on a VM [here][11] (The first link you find downloads the latest release which is HDP-2.5).

You can follow the [tutorial][8] provided by Hortonworks on how to set up the VM on VirtualBox, just keep these things in mind:

1. The downloaded file has an *.ovf* extension. Change this to *.ova* before importing the appliance into the VirtualBox.
2. **Check the settings before running the VM.** By default, the download includes 4 CPUs and 8192 MB of RAM. These settings can't surpass your actual machine capabilities. Otherwise, you'll spend a lot of time trying to force quit the VM.

Run the VM, you'll realise it does not contain any sort of UI, simply open a browser and go to http://127.0.0.1:8888 . Allow pop-ups from this address and go to *Launch Dashboard*. 


Once running do look at the getting the ropes tutorial.
Connect ssh and change admin password.
Explore the dashboard.
Start playing.

[7]:http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-single-node-cluster/
[8]:http://hortonworks.com/hadoop-tutorial/hortonworks-sandbox-guide/#section_2
[9]:https://www.virtualbox.org/wiki/Downloads
[10]:https://support.apple.com/en-us/HT3696
[11]:http://hortonworks.com/downloads/#sandbox