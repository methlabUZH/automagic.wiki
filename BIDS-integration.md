**Automagic** is able to read input dataset that are organised in [BIDS](http://bids.neuroimaging.io/) format as shown in the following example. The example demonstrates how the entire **Automagic** pipeline works. It shows how to read EEG dataset that is structured in BIDS format, preprocess them, making the quality assessment and finally export a final version to BIDS format.

### Read from BIDS folder structure

If the data is in BIDS format, please select the `Data in BIDS format` checkbox in the Main GUI. Automagic will internally use the EEGLAB's `pop_importbids` and merge the EEG data, channel and event information.

The image below demonstrates how the BIDS folder structure of the input data should look like in this case. 

<img src="https://github.com/methlabUZH/automagic/blob/development/automagic_resources/wiki/BIDSStructure_new.png" width="500">


Please note,
- if the `..._electrodes.tsv` or `..._channels.tsv` files are not provided, Automagic will try to import the channel location information from EEGLAB template models. If you provide a channel location file before creating a project (i.e., `loc`, `ced`, `sfp`, etc.), Automagic will overwrite the EEGLAB's template. 
- if the `..._events.tsv` file is not provided, Automagic will not import events to `EEG.events`. 

If the reference channel is not provided in the `.tsv` file, Automagic will search for a reference in `..._eeg.json` file. If the reference is `Cz`, Automagic will automatically add it and it's coordinates to `EEG.chanlocs` (see `systemDependentParse.m`). To make it work, make sure to select `Add a new reference channel` in the `Reference Channel` section (default). 


Sometimes the folder structure is in BIDS format, but the `.json` and `.tsv ` files are not provided (e.g., events are already in EEG structure):

<img src="https://github.com/methlabUZH/automagic/blob/master/automagic_resources/wiki/BIDSstructure.png?raw=true" width="300">

Automagic can deal with this situation too. However, please DO NOT select the `Data in BIDS format` checkbox in the Main GUI. Make sure that the channel information is already provided in the EEG structure or provide the channel location file before creating the project (i.e., `loc`, `ced`, `sfp`, etc.). For a list of available file formats please refer to `readlocs` documentation from EEGLAB. 


Once your data is stored in this format, [run **Automagic**](https://github.com/methlabUZH/automagic/wiki/How-to-start#start-automagic), and [create a new project](https://github.com/methlabUZH/automagic/wiki/How-to-start#how-to-create-a-new-project) with your desired [configuration](https://github.com/methlabUZH/automagic/wiki/Configurations) where you choose the data folder to be the folder containing your dataset organised in BIDS format. If the project is created successfully, you can see **Automagic** recognising the number of subjects and files in your data folder. In this example we let the configuration to be the default configuration recommended by **Automagic** by not modifying anything. We choose a dataset that is obtained with respect to EGI specification and select the preset values of our lab. Therefore we need to simply select the _Use presets of Langer lab for EGI (HCGSN)_ checkbox.

<img src="https://github.com/methlabUZH/automagic/blob/master/automagic_resources/wiki/project-panel.png?raw=true" width="600">

### Start EEG preprocessing
Once the project is created, you can start the preprocessing by simply clicking on _Run_ button in the _Pre-processing_ section at the right side of the GUI. This may take a long time depending on type of the preprocessing you chose and the size of your dataset.

<img src="https://github.com/methlabUZH/automagic/blob/master/automagic_resources/wiki/preprocessing-panel.png?raw=true" width="200">

### Interpolation and quality assessment
After preprocessing, for each file there maybe several channels marked as bad channels, and you may want to interpolate them. Clicking on _Interpolate All_ button starts interpolation of all the channels selected to be interpolated. Additionally you can open the _Data viewer_ or/and _Quality classification_ window where you can observe the dataset visually and [assess the quality](https://github.com/methlabUZH/automagic/wiki/Quality-Assessment-and-Rating). 

<img src="https://github.com/methlabUZH/automagic/blob/master/automagic_resources/wiki/qualityAssessment.png?raw=true" width="400">

## Finalise and export to BIDS folder structure
Once you are totally done with preprocessing and quality assessment, if you have changed any quality assessment configuration, you should click on the _Commit Rating_ button of the _Quality classification_ window to finalise your study. Then by clicking _Export data to BIDS format_ you can export results files including EEG, log files, jpegs, etc. to another selected folder in BIDS structure. The exported results will be saved in a folder called `derivatives/` as specified in BIDS. 

<img src="https://github.com/methlabUZH/automagic/blob/master/automagic_resources/wiki/epxort-to-bids.png?raw=true" width="400">

The results then will be stored in `derivatives/automagic-pipeline`. For each subject there will be a corresponding log file and json file. The log file is a text file describing the preprocessing steps carried out on the EEG file. The json file contains the same information but more machine readable and complied to BIDS specification. Additionally, in `derivatives/code` you can find the code which will reproduce the exact preprocessing with the same parameters. This code however will not reproduce changes made in the quality assessment step.

<img src="https://github.com/methlabUZH/automagic/blob/master/automagic_resources/wiki/BIDSderivatives.png?raw=true" width="400">

## Importing the BIDS folder into Brainstorm
If you choose to continue processing your work in Brainstorm, you will only need the BIDS folder exported from Automagic. 
Firstly, create a Brainstorm protocol with default properties. On the Protocol tree, right-click on the Protocol name and select Import BIDS dataset from the drop-down list. 
In the window that appears, select the 'Folder to import' browse icon and specify the exported Automagic BIDS folder you want to analyse; if you wish to continue processing the results from Automagic, choose the derivatives\automagic-pipeline folder to be imported into Brainstorm. 