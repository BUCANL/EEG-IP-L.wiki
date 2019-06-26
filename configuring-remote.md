# Configuring the Remote
The pipeline is designed to be used to defer computation to clusters of computers. We therefore need to have synchronous copies of all files both locally and on the remote cluster.

## Remote requirements
* `ifort` (Intel C++ and Fortran Compiler)
* `mpif90` (Open MPI 1.X)
* `octave` GNU Octave Interpreter (Must be compiled with Java support)

If these requirements are not met, the pipeline's setup script will return an appropriate error documenting which requirement is missing. In most cases, contacting a system administrator or consulting your cluster's documentation will be required to proceed if a dependency is missing.

## Installation
To synchronize your data/pipeline project directory with the remote cluster, use `scp` or another method supported by your remote cluster administrators. Secure copy (`scp`) will copy all files over the existing files and therefore wastes time transferring files that already exist on the remote. Systems that support `scp`/`ssh` usually will support `rsync` as well. This command only sends the differences between your files and the remote files speeding up your transfer. You may also use a visual diff program like `meld` over `sshfs` which is a "secure shell file system." For Windows a suitable program for `scp` is [MobaXterm](http://mobaxterm.mobatek.net/). For Unix/Linux & MacOS users you will already have `scp` and you likely will also have `rsync`.

Note that using `scp` and its equivalents on the root bids directory will also copy your data to the remote if you have followed the BIDS standard. Sample data may be found at the bottom of the page to prepare for running your first job.

**Setup Script**

On the remote end, do the following:
```bash
cd /path/to/root/of/project
# chmod +x of the setup-remote.sh script is only required if
# coming from a file system that is not posix 
chmod +x ./setup-remote.sh
./setup-remote.sh
```

Note: At this point `./setup-remote.sh` will run various tests and scripts to install the proper octave packages and compile amica. Both Octave and Amica frequently need environment variables to be set in order to properly compile and run. 


Eventually, you will receive the following message for both Octave and Amica:
```
Prompt:We need to load session environment variables for amica
Prompt:Select a file containing environment variables
Note:You may need to select a different version based on your scheduler
File name: [../derivatives/lossless/code/config/amica.sesinit]:
```

* If you are using  Compute Canada's Graham cluster or Cedar cluster you will want to leave this as the default. (Just press enter)
* If you are using Orca or Redfin you will want to use `../derivatives/lossless/code/config/amica-sqsub.sesinit`. 

Note: `setup-remote.sh` has readline enabled so you may use tab completion for the file names.

## Lock Files
If somehow the `setup-remote.sh` script has failed halfway through, mechanisms are in place to make sure that completed steps are not repeated. 

To recompile a pipeline dependency, remove the respective `.lock` file  specified by the script located in `derivatives/lossless/code/misc/locks/`  and run `setup-remote.sh` again.

## Practice Data Files
Sample data and information for your first test runs can be found [here](sample-data).

[ :arrow_right: **Next Step**](running-your-first-job)
[ :house: **Return to Main Page**](https://git.sharcnet.ca/bucanl_pipelines/bids_lossless_eeg/wikis/home)