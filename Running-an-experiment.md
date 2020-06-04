This page document how to run an experiment with scops and cluster instances.

# Pre-requisites

- You need to have uploaded the image of a Slurm-Replay container in your container repository, this image will be instantiated to create a cluster instance. Slurm-Replay can be found [here](github.com/eth-cscs/slurm-replay).

# Preparing the cluster instance

1/ Find a name for the cluster instance, for the rest of the documentation we use the name CI-NAME1

2/ Create a directory with that name, inside the directory you need to add all files required by Slurm-Replay:
- the Slurm configuration files in the directory `slurmcfg`
- the SQL dump of the Slurm database
- the trace and the password/users file created from trace tools of Slurm-Replay

3/ In that directory, you need to add a file `node_resume.lst` which contains a list of nodes that will be assigned initially to the cluster instance

4/ Copy in that directory the scripts to control the cluster instance: `extra_command_slurm.sh`, `extra_end_action.sh` and `extra_start_action.sh`.

As an example, here is a `ls CI-NAME1` on such a directory:
```
ci_CE_ich_20190303000000_20190309235959.trace
ci_CE_ich_20190303000000_20190309235959.trace_etc_group
ci_CE_ich_20190303000000_20190309235959.trace_etc_passwd
extra_command_slurm.sh
extra_end_action.sh
extra_start_action.sh
node_resume.lst
slurmcfg/
slurmdb_tbl_slurm-18.08.8.sql
```

# Edit the scops configuration to use the cluster instance

Once the CI-NAME1 directory is created, we need to configure scops to access it.
For doing so, we need:

1/ Edit the `scops.py` file to add the reference of the cluster instance, you will need to define some parameters such as its predicate functions or its priority parameter. Here is an example:
```
Cluster(location='192.168.0.10:33445',
        priority_w=[500,500],
        share={'mc': 0.19, 'gpu': 0.25},
        predicate=AvgJobWaitTime,
        predicate_values=ga['pred_value'],
        node_types=['gpu', 'mc'],
        observer=SlurmResourceObserver(),
        broker=SlurmResourceBroker())
```
The location is an IP+PORT of where the Slurm-Replay container of a cluster instance is started. You can have multiple cluster instances on the same hosts but need to have a port number with at least a difference of 10 (Slurm-Replay starts many services with unique ports).
You can see an example of 10 cluster instances created in the original `scops.py` file.

# Start the cluster instances

To start the experiment you need to edit and to execute the script `start_exp.sh`.
Edit the script:
- Add in the `ci` array the name of the directory like CI-NAME1,
- Change the working dir to the directory containing the CI-NAME1 directory (variable WDIR)

This script will start the Slurm-Replay containers (more precisely, it will call `start_ci.sh` which will instantiate the container). It is meant to be executed by Slurm and will gather the node list from it, however, the IP of such nodes should match the location defined in `scops.py`

# Start Scops

Once the cluster instances are started, Slurm-Replay will be activated and it will configure itself from the data in the cluster instance directory. Once that is done it will wait for a file to be deleted, such file is outside of the container (mounted inside the container). We can now start Scops and once started to delete these specific files to let Slurm-Replay consume the traces of each cluster instances.

To start Scops, you first need to build the container and instantiate it. Scops should run on a server that can access the nodes where the cluster instances are running (it will access them with REST calls). Inside the container just execute the command `scops` and it will register the cluster instances. Once that is done, delete the aforementioned files to let Slurm-Replay execute the traces.

# End Scops

Once a cluster instance Slurm-Replay has consumed its trace, it will block again for a file to be deleted, this is to synchronise all cluster instances ending (not having jobs running does not mean that a cluster instance does not have nodes to offer). Once such files are created for all cluster instances, you need to delete them and each Slurm-Replay will terminate. Now, you can stop Scops.