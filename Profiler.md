# What is the Profiler
The profiler is a class that helps us write useful information to a file for later use. We are currently using it to help us log timings of different features. Information that is logged using the `profile` method in the class will be in the following form:
(`DATE, PROFILING, DESCRIPTION, TIME TO COMPLETE`). A sample output looks as follows:
```
Thu Mar 24 18:11:34 EDT 2022, PROFILING, setup files and folders, 4
Thu Mar 24 18:11:34 EDT 2022, PROFILING, handle dirty data, 131
Thu Mar 24 18:11:34 EDT 2022, PROFILING, setup the app, 308
```

This information will be store locally on the device as there are too many complexities with getting an Android app to write to an external file. The location of the file is: 
```
/data/data/com.example.notetakingapp/files/ProfileData.txt
```
A output file for the profiler is provided.
[ProfileData.txt](/johnnyleung10/Bloom-Notetaking-App/blob/master/Wiki/ProfileData.txt)

# How to Use the Profiler
On startup in `MainActivity` the profiler must be instantiated and the context of the app must be set in the `init` method.

```
// Instantiate Profiler
val profile = Profiler.instance
profile?.init(this)
```

Timing can be collected by either using `getTimeMillis()` or `measureTimeMillis{}`. After we have collected the timings we can log them out using the `profile` method as follows:
```
profile?.profile(DESCRIPTION, TIMING)
```
# How to Visualize the Data
The data can be visualized using a python script. The output is bar graph similar to the one shown below. 

<img src="/johnnyleung10/Bloom-Notetaking-App/blob/master/Wiki/image.png" alt="drawing" width="400"/>

The various bars represents different features that were timed. The height of the bar is the time it took to complete in milliseconds. If there is multiple times for one description then an average is taken.

To try this visualization out first download this python script [cs_398_data.py](/johnnyleung10/Bloom-Notetaking-App/blob/master/Wiki/cs_398_data.py). Then place the sample ProfileData.txt (provided above) into the same directory as the script. Then run the script to generate the bar graph. Note you will need `numpy` and `matplotlib`.