In order to effectively analyze EEG data, there are several properties of the data that the researcher needs to be aware of. This includes sampling rate, physical locations of the recording sites, and experimental task event marks. Information about these properties needs to be stored with the data and should be stored in a way that other researchers are able to find. BIDS provides a standard to organize data that allows other researchers to effectively find information regarding the study, which enables sharing of study data.

In the BIDS standard, source data can be in a `sourcedata` folder in the root of your project folder. The data in this folder will be raw un-merged and unprocessed files. Additionally, any behavioural data that was collected during EEG recording can also be saved in the `sourcedata` directory. Note, files that have been processed (derivatives of the raw files) are kept separately from the raw files. More information about the BIDS standard can be found [here](http://bids.neuroimaging.io/).

***
[ :arrow_left: **Previous Stage**](initialization-scripts)

[ :house: **Return to Main Page**](home)

[ :arrow_right: **Next Stage**](staging)