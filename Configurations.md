## Setup the configurations

Click on *Configurations* (don’t worry, everything selected is save) to open the configurations GUI:

![](https://github.com/methlabUZH/automagic/blob/master/automagic_resources/wiki/SettingsGUI.png)

### Bad channel detection
**Automagic** offers several methods to detect bad channels that are later interpolated. Typically, either [PREP](http://vislab.github.io/EEG-Clean-Tools/) (Bigdely-Shamlo et al. 2015) or the [clean_rawdata()](http://sccn.ucsd.edu/eeglab/plugins/clean_rawdata0.34.zip) pipelines work very well, so we recommend to choose either of them. We noticed that artifact subspace reconstruction (ASR) in the clean_rawdata() not always yields replicable outcomes, but it might work for your data, so just test it before applying it to your data! An additional method is implemented that searches for residual bad channels after having run the entire preprocessing pipeline. It catches the rare cases when the other pipelines missed a channel with high variance.

### Artifact removal 
In the Artifact removal section you can select EOG-regression and either MARA (Winkler, Haufe, and Tangermann 2011; Winkler et al. 2014) or robust PCA.
* In the EOG - regression (Parra et al. 2005), EOG electrodes are used as a reference signal that is subtracted in proportion to their contribution to each EEG channel. Unless you are using EGI data, indicate the indices of the EOG channels, separated by white space. 
* MARA performs an ICA and detects and rejects artifactual independent components (Winkler, Haufe, and Tangermann 2011; Winkler et al. 2014). The ICA of MARA works best if the data is high pass filtered, so we recommend to filter the data with 1 Hz. Note that this filtering is only temporary and specifically for the ICA. This option will not be applied to the final preprocessed data. Note that MARA requires that EEG channels are labeled according to the 10-20 system. 
* The implemented algorithm of the robust PCA ((Lin, Chen, and Ma 2010) estimates a low-dimensional subspace of the observed data, reflecting the signal that is cleaned from sparse corruptions. This method is generally faster but typically removes less artifacts than MARA as we have observed in validations. Unless you aim to tune the robust PCA, the default parameters work well for many situations. 
### Filtering
* *Line Power*: Indicate if you would like to apply a notch filter to your data. Note that using PREP already takes care of line noise using CleanLine (Mullen 2012). Indicate the line power where your EEG was recorded.
      * **Important**: Please select a line power frequency even if you do not desire to use a notch filter. This information can be used by PREP or later for log files. 
* *High Pass Filter*: Check the box if you would like to apply a high pass filter and indicate the cutoff frequency. The filer order will be estimated according to `eeg_filtnew()` of EEGLAB by default.
* *Low Pass Filter*: Check the box if you would like to apply a low pass filter and indicate the cutoff frequency. The filer order will be estimated according to `eeg_filtnew()` of EEGLAB by default.
### Quality Rating
* The *Overall Thresholds* is a list of absolute voltage magnitudes in mV at which the ratio of data points (i.e. channels x time points) that have a higher absolute voltage magnitude than that threshold is calculated. 
* The *Time Thresholds* is a list of values of standard deviations of voltage magnitudes in mV within time points (across channels) at which the ratio of time points that have a higher standard deviation than that threshold is calculated. 
* The *Channels Thresholds* is a list of values of standard deviations of voltage magnitudes in mV within channels (across time) at which the ratio of channels that have a higher standard deviation than that threshold is calculated.
### Interpolation
* The interpolation method can be selected here. Refer to the help of `eeg_interp()` for details about the options.
### Additional options
These parameters do not affect the preprocessing steps.
* The downsampling only affects the visual representation of your data. A higher downsampling rate will shorten loading times and reduce memory need. In general, a downsampling rate of 2 is a good choice. But this still depends on the size of the EEG.
* By selecting the _Save a `.mat` after each steps_, **Automagic** will save a version of the EEG after each preprocessing step. This allows you to inspect the data and see the effect of each preprocessing step. All these files are saved in the same result folder under the name of `allSteps_'fileName'.mat`. Note that selecting this option will obviously take more disk space after the preprocessing.


## Confirm your configuration 
Finally you can confirm your configurations by clicking *OK*. In the project GUI create your project by clicking the button *Create Project* and a pop up window appears, stating that the Project was successfully created. Depending on the size of your dataset this may take a while.

* Please note that once the configurations are defined and a project is created, all the configurations are fixed and cannot be changed any more to assure that all datasets of a project are identically processed. In contrast to having the configurations fixed, the input files are not, that is, it is always possible to add (or to delete) datasets to a data folder and **Automagic** detects these changes whenever the application is restarted. This guarantees that all EEG files of a project are preprocessed in an identical standardized way.

## Loading an existing configuration
In case you would like to create a new project with the exact parameters from another project,  you can simply click on *Load existing configuration…* and then choose the `project_state.mat` file of the project from which you would like to take the parameters. This will load all the configuration parameters to the GUI, where you can also make modifications before creating the project.
