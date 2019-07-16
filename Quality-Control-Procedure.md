**Table of Contents**

- [Main Procedure](#main-procedure)
- [Loading Files into Quality Control](#loading-files-into-quality-control)
- [Interacting With the Data](#interacting-with-the-data-during-quality-control)
- [Decision Making Criteria](#decision-making-criteria)

# Main Procedure

The quality check (QC) procedure is the process of reviewing the decisions the pipeline has made about your data. During this step, you can manually remove time periods that are messy and components that contain artefacts, as well as manually add back time or components that the pipeline has marked for removal. 

Following the QC initialization procedure, files are ready for the manual QC review and can be loaded via a Batch Context QC script. This script allows for interactive annotation of files, and the exporting of this state after expert review. The input to the QC procedure is `*_qc.set*` files and the output is `*_qcr.set` files. The `*_qcr.set` files are then ready for segmentation and further processing.

The following sections introduce how to load files into the main QC script, use of the QC interface, and suggested decision making criteria.

## Loading Files into Quality Control

**Note:** If you are using an earlier version of MATLAB (pre-2014b) you may need to set the default figure renderer to OpenGL. To do this, type `set(0,'DefaultFigureRenderer','OpenGL');` in the command window.

Initially, the vised configuration for the QC procedure must be loaded. The vised configuration file will load certain settings that are preferable for the QC procedure. Begin by navigating MATLAB to the root directory of the project, and adding the code folder to the path via `addpath code` in the command window. Next, in the command window run `lossless_path` followed by `eeglab`. You should be presented with the typical eeglab interface. Using the menu bar navigate to **File -> Vised Configuration**. You should be presented with the following interface:
![visedConf](/uploads/e333d134c8ccbdc9acfa5c2fad206d15/visedConf.png)

Click **Load vised config** and navigate to `derivatives/lossless/code/config` and select the file `vised_config_qc.cfg`. The above interface should now be populated with values. Click **OK** to proceed.

Next, the history template batch (htb) menu is used to launch the main QC procedure. In the EEGLAB GUI navigate to **File -> Batch -> Run history template batch**. An unpopulated version of the below interface should now be shown. Load a Context configuration file by clicking **Load context config** and navigating to `derivatives/lossless/code/config/contextconfig.cfg`. The context config will provide the location for the log file to be saved. Since the QC script is run locally the default context is sufficient. Load the qc.htb script by clicking **History file** and navigating to `derivatives/lossless/code/scripts` and selecting the `qc.htb` file. To select a file to QC, click **Data file import** and navigate to the file of your choice. Using the **Data file import** button will allow you to load one file at a time.  

**Note:** Multiple files can be QC'd in a single execution by copying and pasting paths relative to the root of the project. A list of files with their paths can be found using the terminal. In a terminal window, navigate to the local project directory and type `find derivatives/lossless/sub-* -type f -name "*_qc.set"`. This will print a list of all your QC-initialized files, including the path. These paths/filenames can be copied from the terminal into the **file** field in the **Run History Template Batch** window, with one path/filename per line.

**Note:** These files should have the "qc" suffix signalling they have completed QC initialization.

The following image shows a completed htb interface to run three face13 files through the main QC procedure:
![qcMain](/uploads/66c3010d73862081cb67b5359003d8e9/qcMain.png)

By clicking **OK**, the QC procedure will be run on selected files.

When you finish the QC procedure, click `Update EEG Structure` and the file will be saved as `*_qcr.set` and `*_qcr.fdt` files

**Note:** If you would like to cancel the QC procedure at anytime **without** saving the progress, you will need to force quite the QC script by typing **[Ctrl + C]** into the MATLAB command window. 

## Interacting with the Data During Quality Control

Throughout the quality check procedure the main window that you will be interacting with is the EEG component data and this is where the marks structure will be saved. 
Various key presses can be used to interact with the data and save decisions about components and time in the marks structure. 

**1. Removing or adding back in a component:** Components that are marked for removal will by grayed out and will have a gray flag beside the component on the left hand side of the component data window. To mark out a component that you would like removed or to add back a component that has been removed, hover over the component and **right click on the mouse**.

**2. Marking out time:** You will interact with the component data window to mark out time. You can use the winrej highlighting tool and left click at the start of the time period that you want to mark for removal and then move the mouse to the end of the time period and left click again. This will highlight the time period light blue. Then hover the mouse over the highlighted time period and click **'m'** on the keyboard to add the gray manual mark. If you want to mark you time that has a non-manual marking (such as ic_hg), you can hover over the marking and select **'s'** on the keyboard. This will highlight the time period and you can then press **'m'** to add the manual marking to this time period. 

**3. Adding time back in:** Time that the pipeline has marked for removal can also be added back in. If you hover over the highlighted area that you want to add back in and press **[shift + m]** the manual marking will be removed. You can then click on the selected area to remove the blue winrej highlight. 

**4. Marking a component ambiguous:** The ambiguous mark is used to identify components that are difficult to classify as artefactual or not. To add the ambiguous mark, hover over the component and press **'a'** on the keyboard. Marking a component ambiguous will change the component colour to blue. This is helpful to keep track of a component throughout a file. For example, the ambiguous mark can be useful when you are deciding between removing a time period or a component due to isolated artefacts and you want to see if the component has more artefacts throughout the file.

**5. Using the overlay:** An overlay of the projected data can be placed on top of the channel EEG data. The overlay shows the data that would be projected back to the scalp from only the remaining components. This means that if a manual mark has been added to a component, the data from that component would not be in the projected data. The projected data can be shown as a gray line on top of the channel EEG data by selecting the EEG channel data window and pressing **'o'** on the keyboard. If you mark a component for removal or add one back in, you can press **'u'** to update the projection, because the projected data will change based on what components are marked for removal. The overlay can be turned off by pressing the **'o'** button again. 

**Note:** The number of channels or components displayed can be changed by navigating to the drop drown menu under **Settings -> Number of Channels to display**.


## Decision Making Criteria
Under construction.


*** 

[ :house: **Return to Main Page**](https://github.com/BUCANL/BIDS-Lossless-EEG/wiki)