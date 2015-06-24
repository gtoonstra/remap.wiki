## General overview

![flow diagram](https://raw.githubusercontent.com/gtoonstra/remap/master/images/flow.png)

There are 2 distinct stages: **map** and **reduce**.

Any number of 'map' processes can run in parallel as long as they perform work on a unique input file.

A mapper creates one or more 'partitions' of the data (a partition set). Each partition is destined for a specific 'reducer' later in the workflow. It is also possible to create multiple **sets** of partitions, which means that multiple 'sets' of reducers will run later to process that output data.

Any number of 'reduce' processes can run in parallel, as long as they perform work on a different partition. (There will never be more reduce processes than there are partitions available.)

##File System

MR requires a file system where nodes can read and write files. 
CephFS is suggested as such a file system, because the use of cephfs can be transparent to the 
end user. This simplifies the setup, because it makes no difference if it's installed or not.

This does require a bit of thinking where files appear and go. There are two different trees that
can be imagined that dictate how files are written by the application; some files are local logfiles
and should be kept on the local disk and not be distributed. Other files are config files or app files
and should be kept on the entire network. Other files are data files that should be distributed
as well.

##Processing requests

The implementation is heavily decentralized. From the outside environment, an app initiator
may send a "processing request" into the network, specifying the number of cores that need to be part
of the processing run. This number is based on the size of the network and the processing priority.
Low priority tasks simply get less cores, high priority tasks get more cores. So lower priority processes run in a more serial fashion vs. more parallellism for high priority tasks.

A core is a temporary process on a machine that hosts a mapper or reducer process. The core is connected to a node daemon, which in turn connects to a messaging pub/sub architecture. This "relaying" mechanism helps to improve performance a bit and it makes more sense functionally. 

A core runs on a node. The number of cores that can be run per node is the number of cores in the CPU - 1. 1 core is always kept free for the node daemon itself and other OS work.

If there are no cores to initiate the app, the initiator prints an error.

The output directory where processed files are to be located may not already exist.

If the app initiator dies, currently running cores will simply continue.

If the app initiator is terminated (Ctrl-C), the initiator sends out a request to stop cores that
may be processing for that jobid.

##The mapper

One mapper is started for each file to be processed. The core daemon has received the following information:
- the in file to be processed
- the directories to produce output files
- the number of reducers per collection.

The core instantiates the file reader, passing the name of the input file. The input file reader is then
ready to produce k,v pairs. Progress is measured by "file size" and the file input reader needs to keep track of that in a sensible way. At a minimum, progress is reported every percentage of processing for a mapping process. The core must at least provide a status report every 5 seconds. If the core does not issue a status report after 12 seconds, it is terminated by the node process.

The core also instantiates formatter plugin objects for the output partitioning sets and a formatter plugin for the final file that the reducer produces.

The output of the mapper can be in any file format imaginable. The implementation for working with those file types is at the discretion of the mapper process, but obviously the reducer must be able to work with that filetype as well ( to read it ). 

Key,value pairs destined for output by a partitioner are kept in memory as long as possible. When the memory size exceeds a specific configured value, the partitioner dumps the contents to disk and starts a new output file.

##The reducer

The reducer has up to as many input files as there are mappers. At this point it is guaranteed that one reducer will process the input files and that there are no keys in the data that should belong to a different reducer.

Prior to starting the reducer, the core sorts the input files. 

In this case, the same core process starts a workflow to deal with a reducer instead. It uses the same process to create an input file reader object, passing in the filename to open. It is single-threaded, so the core opens one input file at a time. 

The reducer produces output files in the final output directory and it overwrites existing files for the partition set it is responsible for.

##Core daemon responsibilities

The core is responsible for maintaining the validity of the output files. A mapper process either succeeds when everything is confirmed processed in its entirety or it fails in its entirety. 

The core daemon should produce 1 minute heartbeats to the app initiator to indicate it is still processing.
This heartbeat message contains a percentage of completeness.

It is not necessary to include any output files, because the output file names can always be derived by other means.

##Directory trees

jobid = a uuid to identify a specific job run.
coreid = locally unique identifier for a core, unique per node.
 
    /remote = mount for distributed file system (ceph). Or... just a created directory on a local system, or a softlink on a local system
    /local = mount for local file system. Always a directory on a local system, or a softlink to some other location
    /remote/job/<jobid> = main directory where a job is initiated
    /remote/job/<jobid>/app = App files are copied here, so that it is known which version of the app was used for the job
    /remote/app/xxx/yyy/zzz = directory to files for a particular application
    /remote/data/xxx/yyy/zzz = data directory with custom hierarchy, user specific, input or output
    /remote/job/<jobid>/part/xxx = Intermediate files destined for reducer xxx
    /remote/job/<jobid>/part/yyy = Intermediate files destined for reducer yyy, etc...
    /remote/cluster/blacklist = A file with blacklisted nodes.
    /local/tmp/<coreid>/whatever = Temporary local files for mappers or reducers, if needed

##Files of interest

    /remote/app/xxx/yyy/zzz/appconfig.json = Configuration file for the app.

    /remote/job/<jobid>/app.log = Global log file that indicates general progress for the run. Written to by the app initiator only.
    /remote/job/<jobid>/jobconfig.json = File indicating how the network resolved nodes/cores to process the application. Explains the config of the job.
    /remote/job/<jobid>/progress/mapper-0000.json = Progress file for mapper 0000, written in 10% quartiles.
    /remote/job/<jobid>/progress/mapper-0001.json = Progress file for mapper 0001, written in 10% quartiles.
    /remote/job/<jobid>/progress/reducer-0000.json = Progress file for reducer 0000, written in 10% quartiles.
    /remote/job/<jobid>/consolidated-progress.json = Consolidated progress file.
    /remote/job/<jobid>/result = Result file for the job: INCOMPLETE, FAIL, OK

##Starting a job

> ./app_initiator com.hooli.mrwordcount /remote/data/gutenberg/txt/ /remote/data/gutenberg/wordcounts/

The initiator must keep running on the console by default. You can add the "-ignore_me" flag to allow the 
cluster to continue processing without the initiator. 

The job can be stopped by terminating the initiator or by issuing a global 'kill <jobid>' command to which
all cores should respond.

##Mapper/reducer file templates

mapper input file: 

can be anything (folder indicated by user). <folder>/file1.txt  (etc)

mapper output file:

purpose = a string identifying the purpose for the reducer. 
reducer-id = the id of a specific reducer
mapper-id = this mapper id
part-id = files created at boundaries of 64MB filesize. 

    /remote/im/<jobid>/<purpose>/<reducer-id>/mapper-<mapperid>-part-<partid>
    /remote/im/<jobid>/default/reducer-0000/mapper-0000-part-00000
    /remote/im/<jobid>/default/reducer-0001/mapper-0000-part-00000
    /remote/im/<jobid>/default/reducer-0001/mapper-0000-part-00001
    /remote/im/<jobid>/default/reducer-0002/mapper-0000-part-00000
    /remote/im/<jobid>/default/reducer-0000/mapper-0000-part-00001
    /remote/im/<jobid>/byage/reducer-0001/mapper-0000-part-00000
    /remote/im/<jobid>/byage/reducer-0002/mapper-0000-part-00000

reducer input file(s):

    /remote/im/<jobid>/<reducer-id>/*
    /remote/im/<jobid>/default/reducer-0001/mapper-0000-part-00000
    /remote/im/<jobid>/default/reducer-0001/mapper-0000-part-00001
    /remote/im/<jobid>/default/reducer-0001/mapper-0001-part-00000
    /remote/im/<jobid>/default/reducer-0001/mapper-0003-part-00003

reducer output file(s):

    /remote/data/<hierarchy>/wordcounts/default/reducer-0000-part-00000
    /remote/data/<hierarchy>/wordcounts/default/reducer-0000-part-00001
    /remote/data/<hierarchy>/wordcounts/default/reducer-0001-part-00000
    /remote/data/<hierarchy>/wordcounts/byage/reducer-0001-part-00000
