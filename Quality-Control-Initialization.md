
Prior to running the quality control (QC) procedure, files from the pipeline must first be initialized. The initialization process is run through the Batch Context `qc_init` script. This script computes [ICLabel](https://labeling.ucsd.edu/tutorial) information and stores it into the EEG structure allowing for the classification of independent components as brain or non-brain sources. 

## Loading Files for the QC Init Procedure

The QC init procedure should be run in MATLAB 2014b or later. Begin by navigating to the root directory of the project, and add the code folder to the path by typing `addpath(‘code’)` into the command window. Next, in the command window run `lossless_path` followed by `eeglab`. For the init procedure you also need to add the matconvnet folder and subdirectories to the MATLAB path by typing `addpath(genpath(‘derivatives/lossless/code/dependncies/eeglab_asr_amica/plugings/ICLabel0.3/matconvnet’));` into the command window. Finally, in the command window type `vl_compilenn` to compile the matconvnet binaries for ICLabel. 

In the EEGLAB GUI, navigate to **File -> Batch -> Run history template batch**. Add a Context config file by clicking **Load context config** and navigating to `derivatives/lossless/code/config/contextconfig.cfg`. Load the qc_init.htb script by clicking **History file** and navigate to `derivatives/lossless/code/scripts/qc_init.htb`. Multiple files can by run through the `qc_init.htb` in a single execution by copying and pasting paths relative to the root of the project. A list of files with their paths can be found using the terminal. In a terminal window, navigate to the local project directory and type `find derivatives/lossless/sub-* -type f -name “*_ll.set”`. This will print a list of all your files from the pipeline, including the file path. These paths/filenames can be copied from the terminal into the **file** field in the **Run History Template Batch** window, with one path/filename per line. 

The input for the QC init procedure is `*_ll.set` files. These are the files that will be produced during the last step of the pipeline. The output is `*_qc.set` files and these files are ready for the QC procedure. 



***
[ :house: **Return to Main Page**](home)