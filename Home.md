# The Lossless Pipeline

**Please note that the Wiki is currently under construction. For any questions please [contact](contacting-us) us.**

This repository consists of the [**BIDS**](http://bids.neuroimaging.io/) Lossless EEG pipeline package that contains everything you need to get started processing large scale EEG data.  

**The following can be found through links below:**
* A fully documented tutorial taking source data from a Biosemi system through each stage of the pipeline
* Complete list of all parameters and their uses
* The motivation and interpretation of the steps of the pipeline
* Overviews of the various diagnostic systems in place
* External links for plugins used

**The Wiki adheres to the following style:**
* Commands that are to be run in either Matlab or the terminal are to be in code blocks (See example below)
* Names of scripts or directories are to be emphasized as such: `hello-world.m` or `derivatives/lossless/code`
* Bold will be used for **emphasis** and menu navigation, such as: **File -> Vised Configuration**

Example code block:
```
EEG = eeg_checkset(EEG);
```

***

# Navigation  
**The Face13 Tutorial**
* **Source to raw:** EEG init and BIDS-ifying
    * [Assumptions and Dependencies](Assumptions-and-Dependencies) 
    * [Downloading the Sample](Downloading)
    * [Init Scripts](initialization-scripts)
    * [BIDS-ifying](bidsifying)
    * [Staging](staging)
* **Raw to lossless:** Running the pipeline
    * [Opening EEGLAB](opening-eeglab)
    * [Setup Context Config](Context-Configuration)
    * [Configuring the Remote](configuring-the-remote)
    * [Running Your First Job](running-your-first-job)
* **Lossless to QC:** Quality control and more!
    * [QC Init](quality-control-initialization)
    * [QC Procedure](quality-control-procedure)
    * [Diagnostics - UNDER CONSTRUCTION](post-processing-script)



**Lossless Pipeline**
* [Updates via Git](updates-and-git-version-control)
* [Directories and Structure](directories-and-structure)
* [Pipeline Scripts](pipeline-scripts)
* [Tuning Cluster Configs](pipeline-cluster-configuration)

**External References and Legacy Help**  
* [BIDS Format](http://bids.neuroimaging.io/)
* [AMICA](https://sccn.ucsd.edu/~jason/amica_web.html)
* [ICLabel](https://labeling.ucsd.edu/tutorial)
* [EEGLAB](https://sccn.ucsd.edu/eeglab/index.php)
* [Contact us](contacting-us)
* [ESS and Raw File Initialization](essinit)

[ :arrow_up: Top of Page](home)  
                                                                                                                                                                                                                                                                                                                                                                                                                          
