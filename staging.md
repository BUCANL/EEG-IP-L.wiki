# Staging Script

This script is optional, but recommended. It is run at the beginning of the `s01_scalpart.htb` script. The location of the staging script can be specified in the scalpart batch configuration file, `c01_scalpart.cfg` in the [staging_script] field. The default is `derivatives/lossless/code/scripts/staging_script.m`. Click [here](https://git.sharcnet.ca/bucanl_eeglab_extensions/batch_context/wikis/tuning-pipeline-configs) for more information about changing the parameters in the batch configuration files.


The purpose of this script is to mark time periods that should be considered **in-task** versus **out-task**, as well as adding other marks based on study-wide parameters, if available. This script may also include filtering the data before the file is run through the following scripts and warping the montage to the standard MNI head. 


**NOTE:**  Examples for EGI and BioSemi will be made available as development continues.

***
[ :arrow_left: **Previous Stage**](bidsifying)

[ :house: **Return to Main Page**](https://git.sharcnet.ca/bucanl_pipelines/bids_lossless_eeg/wikis/home)

[ :arrow_right: **Next Stage**](opening-eeglab)