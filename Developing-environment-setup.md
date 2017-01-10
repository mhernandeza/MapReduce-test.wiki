# Setting up your Hadoop developing environment.

How can you start learning Hadoop? (ask [Quora][1]?) Of course, the answer to this question varies greatly depending on your own learning preferences. In this page, I will outline the diverse resources I found useful to start learning Hadoop. Ultimately, I do describe the hands-on experience into more detail, simply because that was the approach I followed. 

### Before we begin, though... 

I know, I just mentioned I prefer the hands-on experience, but I do recommend learning about the main Hadoop concepts, and making sure you get an overall idea of what Hadoop is, how it works, and its main components, before you start developing any sort of code. Here are some things that might be helpful in fulfilling this purpose:

- **Read Tom White's "*Hadoop: The definitive guide.*", even if it is only the introductory chapters.** Although it may take you a long time to get the full on detail about Hadoop from this book, reading the initial chapters gives you a good background as to why and how this framework was developed. You might begin to understand the type of cases where it is a viable solution, and you will begin to familiarise yourself with the most used Hadoop concepts. 

- **Look for Hadoop videos on YouTube or any other video platform you might prefer, but do not try to follow coding tutorials just yet.** In my experience, short ( 5 to 10 minutes ) videos explaining the main concepts of how something works, do the trick every time I am trying to learn new concepts. Even if you think a lot of the resources are outdated remember, Hadoop was first released in 2007 and its foundations have not changed since.

- **Go through the Apache Hadoop [documentation][2] and [wiki][3], or documentation from different companies that have built Hadoop distribution platforms such as [Cloudera][4], [MapR][5], or [Hortonworks][6].** All of these organisations contain very valuable resources for training users that wish to use Hadoop and hence, do the job at explaining how it works and its core concepts.

Finally, once you feel comfortable with your understanding of the framework, go ahead, get your computer ready for some development.

### Environment setup options.

If you decided to go through the documentation provided by Apache Hadoop you might have seen how to download Hadoop and maybe even came across a tutorial about how to setup your own single node cluster. For sure, setting up a local single node Hadoop cluster can be a valuable learning experience, but it is also a cumbersome job that may take a lot of time from actually developing. If what you want is a quick start into Hadoop development this would not be my personal recommendation, although once you are familiar with interacting with the platform you might want to try this [experience][7] in order to learn about all the quirks Hadoop has. 

On the other hand, if you went through the documentation provided by the different Hadoop distribution platforms you might have learned a couple of things. First, all of these companies provide tutorials for you to learn Hadoop, which is great. And they also provide readily configured virtual machines (VMs) that you can easily run to start interacting with Hadoop, which is the perfect solution for our goal. From all the available distributions I decided to work with Hortonworks Sandbox because it is fully open source, providing multiple tools to work with Hadoop for free. 

[1]:https://www.quora.com/How-should-I-start-learning-Hadoop
[2]:http://hadoop.apache.org/
[3]:https://wiki.apache.org/hadoop/
[4]:http://www.cloudera.com/training/library.html
[5]:https://www.mapr.com/products/apache-hadoop
[6]:http://hortonworks.com/apache/hadoop/
[7]:http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-single-node-cluster/
***

### Setting up the Hortonwork Sandbox

Before you begin following this path it is important that your computer fulfils all the requirements needed for the Sandbox to work. You can check those out [here][8]. In summary, you will need:

1. VirtualBox, at least version 4.2. (You can download it from [here][9]).
2. A **64-bit** machine with a **multi-core** CPU. (For Mac OS X check that [here][10] based on your processor.)
3. At least **8 GB of RAM**.

Download the Sandbox on a VM [here][11] (The first link you find downloads the latest release which is HDP-2.5).

You can follow the [tutorial][8] provided by Hortonworks on how to set up the VM on VirtualBox, just keep these things in mind:

1. The downloaded file has an *.ovf* extension. Change this to *.ova* before importing the appliance into the VirtualBox.
2. **Check the settings before running the VM.** By default, the download includes 4 CPUs and 8192 MB of RAM. These settings can't surpass your actual machine capabilities. Otherwise, you'll spend a lot of time trying to force quit the VM.

Run the VM, you'll realise it does not contain any sort of UI, simply open a browser and go to http://127.0.0.1:8888. Allow pop-ups from this address and go to *Launch Dashboard*. This will open two windows, an Ambari sign-in interface (don't worry, you're not supposed to know what Ambari is or how to sign in) and a Hadoop Tutorial.

At this point, I highly recommend doing the Learning the ropes of the Hortonworks Sandbox [tutorial][12], instead of the tutorial the previous stage opens. I will describe what I found useful from this tutorial next. If you want to look at it into detail you can begin in point *1.4 Multiple ways to execute terminal commands*. 

####Learning the ropes of the Hortonworks Sandbox tutorial summary.

Overall, this tutorial outlines the two main ways that you have to connect and interact with the Hadoop Data Platform (HDP) that has been set up for you on the VM. These two approaches are:

- The Secure Shell (SSH) Method. You connect using your local terminal through a secure shell to the VM in order to run commands right there.
- The Ambari dashboard. Using your browser you can explore different views that have been set for using the different tools provided by Hortonworks to work with Hadoop.

A brief explanation before we begin with these two approaches. The HDP provided by Hortonworks already has some pre-defined profiles depending on the different users (e.g. developer, administrator, data scientist) that might need to learn the tools provided by Hortonworks. They have the following log-in credentials:

| Username   | Password                          |
|------------|-----------------------------------|
| admin      | Will be changed in the next steps |
| maria_dev  | maria_dev                         |
| raj_ops    | raj_ops                           |
| holger_gov | holger_gov                        |
| amy_ds     | amy_ds                            |

####SSH Method

Before you take this credentials to the dashboard and begin exploring, start working with the SSH method. This method is really useful since this will be the actual way in which you might end up interacting with the Hadoop Distributed File System (HDFS) in a real application, and the sooner you get used to it the better. Connect to the VM's terminal root user using `ssh root@127.0.0.1 -p 2222` in your local terminal. 

It will tell you the authenticity of the host can't be established. Continue. It will prompt you for a password, input **hadoop**. It will prompt you to change the root password. Do it, but take note of your new password since you will need it to connect to the VM's terminal. First, input **hadoop** (current UNIX password for the VM), then the new password you want to set up. If this works, you can then use `sandbox-version` to learn a bit more about the environment in which you will be developing.

The next thing you should do is set up the admin password. Run `ambari-admin-password-reset` and follow the terminal process. If the terminal does not say it is restarting the Ambari server then run `ambari-agent restart`. 

Explore a bit around the files and directories contained in the VM. A very useful command you will probably use in future occasions is `scp` which will let you transfer files between your machine and the virtual machine. Let's try it out if you're not familiar with it. 

1. Create a .txt file in your Desktop containing any text you want, called *test.txt*. You  can run `echo ['Your text'] > /path/to/your/Desktop/test.txt`
2. Open a new terminal window on your machine and run `scp -P 2222 /path/to/your/Desktop/test.txt root@127.0.0.1:~/`. This will transfer the file from your machine to the VM. If you want to do the process the other way around (from the VM to your machine just place the VM path first and your path second).
3. On a terminal window that is connected to the root user in the VM run `ls` and you should find your *test.txt* file there.

This might seem like something really simple but you will be using it a lot to transfer the applications you write to test them in the VM. 

#### Dashboard

Now you can log-in to the dashboard provided by Hortonworks. Open your browser and go to http://127.0.0.1:8080. Sign in as **admin** user with the password you previously changed using the terminal. You should get redirected to the Your Views section of the Ambari Dashboard (http://127.0.0.1:8080/#/main/views). Overall, feel free to explore the complete dashboard. Hortonworks provides views for multiple tools that work alongside Hadoop such as Hive, Pig, or Storm. Although they are useful they are outside of the scope of this wiki. Here we will focus on the **Files View**, click on it to familiarise yourself with the UI (http://127.0.0.1:8080/#/main/views/FILES/1.0.0/AUTO_FILES_INSTANCE). It is quite simple and straightforward, which in this case is good. This UI will let you create files or directories within the Hadoop Distributed File System (HDFS). Remember, the HDFS is the module used by Hadoop to distribute the data it stores and it is completely different from your VM local storage, which is also completely different from your machine's local storage. Any file that needs to be processed using any of the tools provided by Hortonworks needs to be stored in the HDFS, hence its importance. Let that sink in for a moment.

In the next post, we will discuss into further detail how to interact with the HDFS to transfer files stored on the VM using the terminal command.  

[8]:http://hortonworks.com/hadoop-tutorial/hortonworks-sandbox-guide/#section_2
[9]:https://www.virtualbox.org/wiki/Downloads
[10]:https://support.apple.com/en-us/HT3696
[11]:http://hortonworks.com/downloads/#sandbox
[12]:http://hortonworks.com/hadoop-tutorial/learning-the-ropes-of-the-hortonworks-sandbox/