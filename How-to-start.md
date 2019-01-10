## Start **Automagic**
To run **Automagic**, start Matlab and change your working directory to the unzipped folder `automagic-master/`:
```
>> cd path/to/automagic-master
```
   * Please **avoid** adding **Automagic** manually to the Matlab path. Avoid any use of `addpath(genpath('automagic-master'))` or `addpath(genpath('eeglab'))` in order to avoid conflicts.

While your working directory is `augomaic-master`, type 
```
>> runAutomagic
``` 
in the Matlab command line. **Automagic** will be started, necessary paths will be added to the path, and the project GUI will appear:

 
<img src="https://github.com/methlabUZH/automagic/blob/master/automagic_resources/wiki/mainGUI.png" width="600">

## **Automagic** directory hierarchy
Automagic assumes that EEG recordings are stored within a folder of each subject. Each subject is stored in a data folder: 

<img src="https://github.com/methlabUZH/automagic/blob/master/automagic_resources/wiki/image3-17.png" width="400">

The preprocessed data is stored in the results folder and contains for each EEG file one preprocessed EEG file (i.e. `gip_Sub-01-task-rest-EEG-01.mat`), reduced EEG file (`reduced_Sub-01-task-rest-EEG-01.mat`),  methods logfile(`Sub-01-task-rest-EEG-01_log.txt`), visual output (`Sub-01-task-rest-EEG-01.jpg`), one visual output of the original file (1Hz filtered, `Sub-01-task-rest-EEG-01_orig.jpg`), and one file with the data after all preprocessing steps (if the option *save a .mat file is activated*):

<img src="https://github.com/methlabUZH/automagic/blob/master/automagic_resources/wiki/image1-19.png" width="400">

## How to create a new project
Below are the steps to take in order to create a new project. Some steps are then explained in more details in the following subsections. 

1. Start **Automagic** (as explained above)
1. Navigate to the drop-down list *Select Project*
1. Select *Create New Project…*
1. Name your project 
1. Provide the file extension (case-sensitive) that corresponds to your data file format (e.g. `.set`, `.mat`, `.raw`, `.RAW`, `.edf` ...). 
1. Choose the Data folder (where the raw data is located). This folder must have the structure as explained in the [previous section](https://github.com/methlabUZH/automagic/wiki/How-to-start#automagic-directory-hierarchy). In addition to this, the [BIDS folder structure](https://github.com/methlabUZH/automagic/wiki/BIDS-integration) is also admissible.
1. Optional. **Automagic** suggests a new path to save the result files based on the selected *Data Folder*. You can however change this to any other path by choosing the _Results folder_.
1. By typing the channel indices (not the labels!) into the field *Exclude channels* you can exclude channels from further processing 
1. Set the channel location file:
    * Unless your data contains an EEGLAB EEG structure with channel locations (`EEG.chanlocs`) included, you need to provide a file supported by EEGLAB `pop_chanedit` function, in which channel locations are specified. In the case of an EGI file (128(+1) and 256(+1) channels) where you select to use the Langer lab preset values, you do not need to provide this information.
    * The *Channel location file* (with the full path).
    * The *Channel location file type* must specify the type of the file as required by `pop_chanedit` (eg. `.sfp`, `.xyz`, etc.).
1. Indicate the sampling rate in Hz unless it is indicated in the EEG structure (`EEG.srate`). This is specially the case for `.txt` formats where there is no sampling rate in the structure.
1. If a specific reference channel is included in your data, please indicate the index of that channel so it is excluded from the bad channel detection. 
1. Please note that if you have Electrical geodesics (EGI HCGSN) recordings with 128 and 256 channels (or if the reference is included 129 and 257 respectively) you can select the default recommended values for the above steps by simply choosing _Use presets of Langer lab for EGI (HCGSN)_.

By now you could simply press the *Create Project* button and you would have created a new project, ready to be preprocessed. However, before pressing on *Create Project*, you can change the default [**configurations as explained here**](https://github.com/methlabUZH/automagic/wiki/Configurations) for the preprocessing methods that are implemented **Automagic**. 

If the steps above are ambiguous or you are simply curious to know more, following subsections explain in more detail:

### File extension
Currently **Automagic** uses five different functions to read files with different extensions. For `.mat` EEG files, `load()` the usual built-in function of MATLAB is used. For `.txt` files `pop_importdata('dataformat','ascii', ...)` is used. `pop_loadset` is used to load `.set` files and `pop_biosig` is used for `.edf` file formats. Finally any other extension will be read through `pop_fileio`. If the extension is not supported by `pop_fileio` an error will occur.

| extension               | function      |
| -------------           |:-------------:|
| `.mat`                  | MATLAB `load()`                                  |
| `.txt`                  | `pop_importdata('dataformat','ascii', ...)`      |
| `.set`                  | `pop_loadset(...)`                               |
| `.edf`                  | `pop_biosig(...)`                                |
| `.raw`, `.dat`, etc.    | `pop_fileio(...)`                                |

If you believe any important file type is missing please let us know.

### Exclude channels
Sometimes you may want to carry out the preprocessing on only a subset of the EEG channels and not all of them. In **Automagic** you can always write down the indices of these EEG channels in the _Exclude channels_ section.

* **Important note** It is important for *Automagic* to provide a correct channel location (either the path to the channel location or having it as an EEG attribute (`EEG.chanlocs`)) where for each channel in the `EEG.data` data structure a corresponding location exists. If however `EEG.data` has more additional channels than `EEG.chanlocs` such as event channels, you should **NOT** try to exclude those channels using _Exclude channels_ field so that "it works".

### Channel location

### Reference channel

### Preset values of Langer lab 

## Deleting a project 		
Click on _Delete Project_ in the lower right corner of the study panel. A dialog box will appear. Take responsibility by clicking on *Delete*.
 	
**Note**: This will only delete the file named `project_state.mat` in the data folder and remove the project from the **Automagic** GUI. You data will remain in both directories data and results folder.
Please use Finder (Mac), Explorer (Windows) or your Linux equivalent to delete your results folder and/or data folder.

