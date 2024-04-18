This is the second tutorial on how to use `JeFaPaTo.`
In the first tutorial, we create an 'EAR score` times series using the facial feature extraction GUI.
If you haven't done that yet, then please [check it out](https://github.com/cvjena/JeFaPaTo/wiki/Tutorial-%E2%80%90-EAR-Score-Extraction)!

This tutorial will take this time series, automatically extract the blinks, and create a summary.
In the end, our goal is to recreate the following visual summary!

![target](https://github.com/cvjena/JeFaPaTo/assets/13612390/a629cb72-b463-4900-8f0e-5e820662b420)

If you encounter any problem in understanding this tutorial, or `JeFaPaTo` behaves differently from what is expected, then do not hesitate and create a [new issue](https://github.com/cvjena/JeFaPaTo/issues/new), and we will try to help you.

During this tutorial we focus on the 240 FPS examples `ear_score_240.csv` in the [examples](https://github.com/cvjena/JeFaPaTo/tree/main/examples) folder of the repository.

## Blinking Extraction GUI - Selection

`JeFaPaTo's` GUI is built up using a vertical tab system to distinguish between the tasks (facial feature extraction and blinking extraction). 
To extract `blinks`, please select `Blinking extraction` in the tab menu in the upper left corner of the GUI (the red arrow).
Please note that this view is not the default view, so ensure you are in the correct window. 

![00_Overview_selection](https://github.com/cvjena/JeFaPaTo/assets/13612390/d73cbcb8-f713-4c3e-936f-33ac5cee2e3a)

## 0. GUI Overview

Before we start with the extraction of the `blink`, we will first give an overview of how the GUI is setup.
It follows the same general structure as the facial feature extraction.
On left side, you can see the displayed information, and on the right side all settings and interactions are displayed.
As the GUI consists of many elements, we grouped them by utility and will explain them now in more detail (each enumerate item belongs to one of the red boxes in the image below).

1. Blink Extraction Preview
    * This area will be the main area where the extracted blinks will be shown.
    * This area will automatically update once you have run the extraction with appropriate settings.
    * Furthermore, you can see in the upper-left corner that it consists of two more tabs. This will be used for the table and visual summary, once all blinks have been confirmed.

2. EAR Score plot
    * This graphs shows the ear plot for the left eye and right eye. Also here we will follow the same the color scheme for right being `red` and left being `blue`.
    * The x-axis is the video time and the y-axis the `EAR score` value between `0` and `1`. 
    * You can fully interact with the graph by zooming, scrolling, and panning. However, depending on the size of your time series this might be a bit laggy.
    * By default `JeFaPaTo` tries to load the correct `EAR score` colums from the according `.csv` file. If this fails or is incorrect, you can manually correct this using the selection menu in box `box 4`.
    * You can load your `.csv` feature file also by dragging and dropping it onto the graph. Please note, any prior analysis you have done before without saving, will be lost.

3. Face Preview plot
    * This is quality of life feature to display the actual frame for each blink. If you do not have the original video from which the `EAR score` was extracted no issues arise.
    * After the blink extraction, you can click on the the rows in the table in `box 1` and the corresponding frame of the video will be displayed. This way, you can confirm whether the automatic labeling of the blinking state as `partial` or `complete` was correct
    * Currently the videos can only loaded via dragging and dropping them into this area.

4. Feature Selection
    * Once you have loaded a `.csv` feature file, we try to load the correct colums from the data. However, if this fails you can manually correct them the fit to the left and right eye.
    * If you obtained or modified the column header of the `.csv` file, please double check if we loaded them correctly.

5. Settings Menu
    * This menu pane contains the settings and interactions for the blinking extraction. If no file is loaded, this menu is disable by default. All settings are restored from the last active `JeFaPaTo` session.
    * The actual usage will be explained later in the tutorial.
    * On the top of the settings you will find a help button which display recommended settings for the extraction. Addtionally, each setting has its own dedicated help button to acces some help information (either by `hovering` or `pressing` the `?` button)
    * On the bottom you can see the `Extract` button, which will trigger the extraction algorithm. Afterwards, the `Summary` button becomes enabled such that you compute statistics after checking the extraction (if neeeded). 

6. Export
    * Once you have `extracted` the blinks, the export function will be available (even if you haven't computed the `Summary` yet)
    * Depending whether you have computed the summary or not the exported files will look slightly different.
    * If you choose `Excel` as the format, then all information will be saved in a single excel file and the results will be stored in separate sheets.
    * If you choose `CSV as the format, then all the information will be saved in separate `.csv` files.

7. Graph Interaction Menu
    * These buttons simplify the interaction with the `EAR score` graph.

![00_Overview_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/6cc07f1c-1dfc-4f4a-b9fa-f74679ef9aa3)

## 1. FileLoading

During this tutorial we focus on the 240 FPS examples `ear_score_240.csv` in the [examples](https://github.com/cvjena/JeFaPaTo/tree/main/examples) folder of the repository.
You can load this file either by dragging and dropping it into the graph area (`box 1` in the image below) or using the button in the upper-right corner.
After the file is loaded successfully, the full `EAR score` time series will be shown for the left (blue) and right (red) eye.
However, as try to find the correct column headers in the feature `.csv` file, errors could happen.
Therefore, you can manually check, and correct if necessary, the selected columns by using the drop down selected for the left and right eye (see `box 2`).

After the file is fully loaded, the extraction settings menu becomes enabled (see `box 3`).
In the next section we will show how to interacti with it and how to get some help for the features.

At this point you can interact free with the full graph by scrolling, zooming, and panning.
In the lower-left corner a `A` might appear (default feature of the used plotting library), you can press it to auto-scale the graph to fill the complete x and y axis ranges.

![01_FileLoaded_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/f55b85f1-cc71-4815-b077-f0c4a41d3e5f)

## 2. Help Settings

Before you we start the extraction, you can access the help any time inside of `JeFaPaTo` by pressing the help button ontop of the settings menu.
This will cause a new help window to appear, in which all the information is shown including recommended settings for `30 FPS` and `240 FPS`. 

![02_HelpSettings](https://github.com/cvjena/JeFaPaTo/assets/13612390/1238d047-15a0-4612-a5f0-742dc9d784dd)

## 3. Extraction Settings

After you read the recommendations for the `240 FPS` case, we are now going to set the values accordingly.
We build the extraction algorithm based on the `scipy.signal.find_peaks` algorithm, hence we follow a similar naming scheme.
If somehting is unclear for a certain value, press the `?` button to get some more help inside of `JeFaPaTo`.

Currently, most settings are given in the measurement of `frames`.
We opened a new issue to make them frame-invariant and give everything in `ms` instead, thus only the `FPS` selection matters.
Furthermore, we developed a [parameter-free extraction algorithm](https://github.com/cvjena/ESPBM), which will be likely added in a future version of `JeFaPaTo`.
For now, we go through the existing settings and their recommened values for `240 FPS`.

* **Minimum Distance**: describes how many `frames` between two blinks apexis should be required.
* **Minimum Prominance**: describes the minimum prominance of blink in `EAR score`. Given that a person has a open eye score of 0.3 only values below 0.2 would be considered blinks.
* **Minimum Internal Width**: describes the minimum length a blink should have. This values is used to capture outliers and small unwanted peaks due to the recording.
* **Maximum Internal Width**: describes the maximum length a blink should be. This value helps to distinguish between short blinks and full long eye-lid closures.
* **Maximum Matching Distance**: describes how many frames are allowed to be between a left and right eye blink to be considered a match. We attempt to match blinks of the left and right eye, and small asynchronsity might appear.
* **Partial Threshold Left**: is the value for labeling a blink either `partial` or `complete`. By using the value `auto` the splitting is learned in a data driven way using Otsu's algorithm.
* **Partial Threshold Right**: same as for the left eye.

* **Smoothing**: We support optional smoothing by using a `Savgol Filter` onto the `EAR score` time series. We recommend a **windowsize** of `7` and a polynomial degree of `3`.

After you set these values, press the `Extract Blinks` button below the settings and we can take a look at the extract blinks.

![03_HelpSettings_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/393f408f-5145-4ce7-ae22-41478e261a3a)

## 4. Extraction

Once you have pressed the extraction button and the processing completes, a table will appear in the `box 1` area.
There all extracted and matched blinks for the left and right eye will appear.
Also each blink will be labeled either as `partial` or `complete`.

In the graph below (`box 2`) you can see that blinks also have been annotated there with either a circle for `complete` or triangle for `partial`.

At this point, the `Compute Summary` buttons is enabled (see `box 3`) and the current state can be exported (see `box 4`).

If an error occurs during the extraction, a pop-up window will inform the user.
Please note, if there is an issue with settings configuration leading to invalid results, the user should first try to solve these issues themselves.
If an unexpected code error arises, the user should open up a [new issue on Github](https://github.com/cvjena/JeFaPaTo/issues/new), such that we can investigate the underlying cause.

Before we now create a summary of the blinks, we now elobarate on how to check if the extracted blinks are valid, in case the user wants to confirm it.

![04_ExtractSmooth_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/df5b3f3c-b42f-480b-9969-7bb16f1164a1)

## 4.1 Optional - Checking with a video

As mentioned in the [GUI overview](https://github.com/cvjena/JeFaPaTo/wiki/Tutorial-%E2%80%90-Eye-Blinking-Extraction#0-gui-overview) the user might drag and drop a video into the according GUI area to match extracted blinks and video frames for manual confirmation.
In our case we have the original 20 minute video of the test person and give it just as an example.
Please note for really long videos (1h+), there is an [issue with the frame computation](https://github.com/cvjena/JeFaPaTo/issues/7) which might introduce some offsets.
However, the cause is the underlying library for accessing the video stream data and not `JeFaPaTo` itself, but we still going to address this issue. 

By default, after loading the video, the first frame will be shown, and a simple face detection algorithm tries to center around the facial area.
Please note, that we assume that only one person is visible in the frame.

![05_VideoLoaded_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/45fded4c-5826-434a-9b2a-89de09d199e2)

If you now interact with the table clicking on any of the rows (see `box 1`) below, the GUI will shift its focus on that exact frame.
In that movement the graph below with center its view around that blink's apex (see `box 2`) and the according frame (see `box 3`) will be loaded from the video.
This way, you can either confirm or change the annotation label for the left and right eye by using the drop down menu there.
The colors help to identify the according label, `white` for not a blink, `yellow` for a partial blink, and `green` for a complete blink.
The label `None` might appear if a left or right eye blink happened with the other eye.

The user now can go through the whole table to check the labeling state.
Once this optional step is done, the Summary can be computed.

![06_VideoAnnotatedClick_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/5c231355-e0f9-43a7-95e7-c82d6235c6d1)

## 5. Summary

At this point we assume that the annotations and blinking have been corfirmed (if necessary).
Now we are going to compute the statistic of the blinks to get a nice overview of what has happened during the video.

First of all the button `Compute Summary` has to be pressed.

![07_BeforeSummary_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/87dae28b-c9d8-44e8-8958-eddcfd802d51)

After that, the GUI should also automatically switch to a new tab (see `box 1`) image below.
Here the interesting statistics are listed as a simple table (which will be also saved during the `Export` step).
But we are now going to switch to more interesting and comprensive visual summary.

![07_SummaryTable_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/24f3094a-d754-485a-ba56-01d44fa6b8e6)

For that, switch the according tab (see the red arrow image below).
Now the visual summary should be visible and gives you insight how the blinking behaviour varies throughout the video.
For more information how to read this graph, please see the main [wiki entry](https://github.com/cvjena/JeFaPaTo/wiki#visual-summary).

![07_SummaryVisual_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/ca44b08b-4ed4-4dd1-a8f9-6aad17865004)

## 6. Exporting

In this last step we are going to discuss how to export the results of `JeFaPaTo`.
First, we export the extracted blinks, the matched blinks table, and (if you computed the summary) the summary table.
This can be done by pressing the `Save` button in the export menu (see `box 1`).
The files are automatically saved next to the original input `.csv` file and can now be opened by other programs for further analysis.
Depending on the export format you chose, the resulting files might vary (see the GUI overview for that).

![08_Export_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/9f5cf096-918c-4114-9ea9-a1a4161b47f6)

Here we show the resulting files `Excel` looks opened in `LibreOffice`.
You see the same tables as in `JeFaPaTo` with same column naming as in the GUI (see `box 1`).
Each of the tables is saved in the corresponding sheet (see `box 2`).

![08_ResultsFile_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/680b268e-4f28-40ae-bbcf-c6aee6650ee1)

### 6.1 Exporting the visual summary

To export the visual summary, we rely on the saving interface of the [pyqtgraph](https://pyqtgraph.readthedocs.io/en/latest/).
You can open the saving menu, by right-clicking the graph and select the `Export` option in the flowting window menu.

Once this window opened (see `arrow 1`), select `Image File` (`arrow 2`).
Now you can change the resolution of the graph (`arrow 3`).
Lastly you can either `copy` the graph to your clip board (`arrow 4`) or `export` to your local hard drive (`arrow 5`).

![08_ExportGraph_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/14cdcd04-7f0e-4087-8e93-53d12a2446a9)

## Last words

This would be the end of the tutorial how to extract blinks!
Now you can use the resulting files to do some statistical test among in your favoriute other tool, suchs as `scipy`, `R`, or even `SPSS`.
If you still have issues or other problems, please create a [new issue on Github](https://github.com/cvjena/JeFaPaTo/issues/new) so we can easily help you!
