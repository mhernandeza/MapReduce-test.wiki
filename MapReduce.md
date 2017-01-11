# Writing and running your own MapReduce Java implementations

Now to some practical experience, finally. I know it took a while but you will appreciate how simpler the concepts of MapReduce become once you had already understood everything else, plus have the proper setup to run your code. In this page, I will outline some concepts you need to know in order to understand why and how the MapReduce algorithm is essential in Hadoop. Furthermore, I will explain the “Hello world!” for MapReduce programs, a word count.

### Understanding MapReduce

As we already mentioned, Hadoop distributes the packaged code to process the data it stores to every node in the cluster. Basically, each machine runs the processing code in parallel and then, the overall result is obtained as part of the MapReduce implementation. In order to achieve this, a Hadoop cluster contains a master node and multiple worker nodes. The master node receives the MapReduce jobs from the clients and assigns the tasks to the worker nodes. When a worker node receives one of these tasks it instantiates either the mapper or reducer (depending on the task received) and runs the specified procedure. Throughout the entire task, a TaskTracker monitors the process. This TaskTracker is located on every worker node and reports back to the master node. The master node contains a similar kind of software called JobTracker which supervises the MapReduce job. 

As you probably already guessed, the MapReduce job contains a Map and a Reduce stage. In the map stage, there are multiple Mappers running simultaneously in separate nodes, and there might be one or multiple Reducers in the reduce stage. The Mapper reads data as a key/value pair, and it outputs an intermediate list of key/value pairs. If after the processing there is no data to map then it sends an empty list. Once all the Mappers have finished their tasks, the Reducer(s) begins to work, it collects all the results provided by the Mappers and combines them to get an overall result. It also outputs a key/value pair list, but it only contains a single value for every different key obtained from the intermediate maps. It is very important to mention that the characteristic where the Reducer(s) begin running once all the Mappers are done is inherent to Hadoop. A MapReduce program can have 4 different portions: the RecordReader, Mapper, Partitioner and Reducer. As a Java programmer, you are expected to produce at least the Mapper and Reducer, in addition to a driver code that sets the configurations for the Job; we will see this next.

### Writing a MapReduce implementation with Java

If you look online for examples of MapReduce codes implemented with Java, be sure that they are using the **org.apache.hadoop.mapreduce** package. There is an org.apache.hadoop.mapred package which is the old version of the MapReduce API, which implementation varies. As I already mentioned, we will be developing a MapReduce job with Java that works as a word counter. If you wish you can clone the code from [this](https://github.com/mhernandeza/MapReduce-test) repository. It is a Maven project so you can import it to any IDE of your preference (of course you need to have Maven installed on your computer to import the proper packages and plugins). First, we will look into the Mapper code, then we will analyse the Reducer code, and finally we will look into the details of the driver code.

#### Mapper

Here you need to implement the logic that determines the type of data that will act as a key or as a value. For some examples, the data is stored as the key and the value is something relevant to it. However, this might not be the case every time you implement a MapReduce job, sometimes the keys might not concern the programmer.  In the end, this always depends on the implementation you are giving it. Here is the Mapper class provided by Hadoop and the methods you need to implement. It is important to note that with both the Mapper and the Reducer the methods will be run in the same order everytime `setup -> map -> cleanup` or `setup -> reduce -> cleanup`.

```
public class YourMapper extends Mapper<KEYIN, VALUEIN, KEYOUT, VALUEOUT> {
    
    public void setup( Context ){
        // Opportunity to do something before the mapping process begins.
        // Optional implementation.
    }
    public void map( Object, Object, Context ) throws IOException, InterruptedException {
        // Code that maps the data read by the Mapper.
    }

    public void cleanup( Context ){
        // Opportunity to do something after the mapping process is done.
        // Optional implementation.
    }
}
```
For a word count example, the key is the word that you will be counting and the value will be the number of times that word can be found in the file used as input. Since the main purpose of the Mapper, in this case, is finding every different word that can be different in the document, whenever we read a word we will put it on the map with a value of 1 repetition. 
```
public class VoteCountMapper extends Mapper<Object, Text, Text, IntWritable> {

   private final static IntWritable one = new IntWritable( 1 );
   private Text candidate = new Text();

   public void map( Object key, Text values, Context context ) throws IOException, InterruptedException {
      StringTokenizer words = new StringTokenizer( values.toString() ); // Every word found on the data read is separated
      while ( words.hasMoreTokens() ) {
         candidate.set( words.nextToken() ); // Sets the Text type variable with the word
         context.write( candidate, one ); // Writes it to the context of that Mapper
      }
   }
}
```
#### Reducer

Here you have to implement the data that will get the overall result from all the information sent by the Mappers. As you can see the class is similar to the Mapper, containing the same methods to implement.
```
public class YourReducer extends Reducer<KEYIN, VALUEIN, KEYOUT, VALUEOUT> {
    
    public void setup( Context ){
        // Opportunity to do something before the reduction process begins.
        // Optional implementation.
    }
    public void reduce( Object, Object, Context ) throws IOException, InterruptedException {
        // Code that maps the data read by the Mapper.
    }

    public void cleanup( Context ){
        // Opportunity to do something after the reduction process begins.
        // Optional implementation.
    }
}
```
For the Reducer, in the word count example, you have to iterate through equal keys to sum the number of times they were found by every Mapper.
```
public class VoteCountReducer extends Reducer<Text, IntWritable, Text, IntWritable> {

   private IntWritable result = new IntWritable();

   public void reduce( Text key, Iterable<IntWritable> values, Context context ) throws IOException, InterruptedException {
      int count = 0;

      for ( IntWritable value : values ) {
         count += value.get(); // Adds the amount of repetitions a word has.
      }
      result.set( count );
      context.write( key, result );
   }
}
```
#### Driver

Here you get the chance to initialize the configuration for the MapReduce Job, submit it, and check its state. As you can see, here is where you decide the type of data the Mapper and Reducer will be using. If it is simpler for you to determine this before writing the other two stages of code then feel free to do so to better your understanding. 
```
public class VoteCount extends Configured implements Tool {

   public static void main( String[] args ) throws Exception {
      int res = ToolRunner.run( new Configuration(), new VoteCount(), args );
      System.exit( res ); // Exits with a 1.
   }
   
   public int run( String[] args ) throws Exception {
      if ( args.length != 2 ) { 
         System.out.println( "Incorrect input, expected: [input] [output]" );
         System.exit( - 1 );
      }
      
      // Create new Job
      
      Job job = Job.getInstance( new Configuration() );
      job.setJarByClass( VoteCount.class );
      
      // Set job-specific parameters
      
      job.setOutputKeyClass( Text.class );
      job.setOutputValueClass( Text.class );

      job.setMapperClass( VoteCountMapper.class );
      job.setReducerClass( VoteCountReducer.class );

      job.setInputFormatClass( TextInputFormat.class );
      job.setOutputFormatClass( TextOutputFormat.class );

      job.setMapOutputKeyClass( Text.class );
      job.setMapOutputValueClass( IntWritable.class );

      FileInputFormat.setInputPaths( job, new Path( args[0] ) );
      FileOutputFormat.setOutputPath( job, new Path( args[1] ) );

      // Submit job and poll its status.
      
      job.submit();
      return job.waitForCompletion( true ) ? 0 : 1;
   }
}
```
### Running your implementation with Hortonworks Sandbox

Once you have written the code, package it into a .jar file. The maven project is already configured to do so, simply run on your project’s root folder `mvn package`, and in the target directory, you will find the .jar file produced. Copy this file to the VM with `scp` and generate an input .txt file that is stored in the HDFS, you can decide whichever location. Note that running this code will produce a folder in your HDFS with two files, a _SUCCESS file (if the job is successfully completed), and a file with your processed data.  To try your code out run `hadoop jar yourJarFile.jar /path/to/your/input/file.txt /path/to/your/output/folder/`. Note how the driver code parses the user input to make sure the two paths are submitted as arguments.
