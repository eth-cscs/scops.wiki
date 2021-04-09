This page document how to run an experiment with scops and cluster instances.

# Pre-requisites

- You need to have uploaded the image of a Slurm-Replay container in your container repository, this image will be instantiated to create a cluster instance. Slurm-Replay can be found [here](https://github.com/eth-cscs/slurm-replay).

# Preparing the cluster instance

1/ Find a name for the cluster instance, for the rest of the documentation we use the name CI-NAME1

2/ Create a directory with that name, inside the directory you need to add all files required by Slurm-Replay:
- the Slurm configuration files in the directory `slurmcfg`
- the SQL dump of the Slurm database
- the trace and the password/users file created from trace tools of Slurm-Replay

3/ In that directory, you need to add a file `node_resume.lst` which contains a list of nodes that will be assigned initially to the cluster instance

4/ Copy in that directory the scripts to control the cluster instance: `extra_command_slurm.sh`, `extra_end_action.sh` and `extra_start_action.sh` that are located in `ci_template_PizDaint-slurm-18.08.8`.

As an example, here is a `ls CI-NAME1` on such a directory:
```
ci_CI-NAME1_20190303000000_20190309235959.trace
ci_CI-NAME1_20190303000000_20190309235959.trace_etc_group
ci_CI-NAME1_20190303000000_20190309235959.trace_etc_passwd
extra_command_slurm.sh
extra_end_action.sh
extra_start_action.sh
node_resume.lst
slurmcfg/
slurmdb_tbl_slurm-18.08.8.sql
```

# Create a file to be used by scops to obtain the cluster instance configuration

Once the CI-NAME1 directory is created, we need to configure scops to access its configuration.
For doing so, we need:

Create a JSON file as follow shown in `ci_template.json`:
```
{
    "name": "CI-NAME1",
    "group": "CI-GROUP",
    "node_types": [ "mc", "gpu" ],
    "model": {
        "pw": [ 0, 0],
        "share": {"mc": 0, "gpu": 0},
        "pred": "mypredfunction",
        "pred_value": [0]
    },
    "deploy": {
        "context": "..",
        "trace": "ci_CI-NAME1_20190303000000_20190309235959.trace",
        "template": "CI-NAME1",
        "nodelist": "nid[00000-00001]"
    }
}
```
you will need to define some parameters such as its predicate functions and values (pred, pred_value), its priority weight parameters (pw) or its share of resources (share). For deployment, it should also includes where to find the trace (trace) and for docker deployment it should also include the context, nodelist and the repository where to find the Slurm-Replay files.

# Start scops and the cluster instances

To start the experiment with Slurm as a node provisioner for the deployment:

1/ you need to edit the deployment scripts in `deployment/slurm` to setup the right path for variable `WDIR`, `LDIR`, `DATA_PATH`, `DATA_EXEC` and `CI_PATH` for `deploy_cis.sh` `deploy_msa.sh` `start_ci.sh` and `start_msa.sh`.

2/ in `deploy_cis.sh` you also need to setup the variable `ci` such as `ci=( "CI-NAME1")` for instance.

3/ To start the experiment with Slurm you need to execute `deploy_msa.sh` and then `deploy_cis.sh`.

The script `deploy_msa.sh` will start the microservices. The elastic microservice will wait for all cluster instances to be registered before to start doing resource distribution. Such cluster instances are registered by invoking a REST endpoint of the register service also started by `deploy_msa.sh`.
 
Once the cluster instances are started, Slurm-Replay will be activated and it will configure itself from the data in the cluster instance directory. Once that is done it will wait for a file to be deleted, such file is outside of the container (mounted inside the container).
When the elastic service has acknowledge all cluster instances and all cluster instances have been deployed and are blocking, we can now initiate the experiment by deleting these specific files to let Slurm-Replay consume the traces of each cluster instances.

# End Scops

Once a cluster instance Slurm-Replay has consumed its trace, it will block again for a file to be deleted, this is to synchronise all cluster instances ending (not having jobs running does not mean that a cluster instance does not have nodes to offer). Once such files are created for all cluster instances, you need to delete them and each Slurm-Replay will terminate. Now, you can stop all microservices.