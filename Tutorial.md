This page contains an overview of the tutorials on how to use `JeFaPaTo.`
We focus on these tutorials to be short when using the GUI version of our tool.
After that, you should be able to use the tool independently and adapt the settings or workflow to your needs.

For now, we explain how to extract the EAR score and, afterward, the actual blinks from the time series.
All steps include annotated images with `red` boxes, arrows, or numbers to guide you through the UI and UX.
If you have any problem with something being unclear, please open an [issue](https://github.com/cvjena/JeFaPaTo/issues) so we can improve the wiki tutorials together for other users 😄 

# EAR Score Extraction

This first tutorial deals with extracting the [EAR score](https://vision.fe.uni-lj.si/cvww2016/proceedings/papers/05.pdf) based only on a video recording of a person.
This is the base baseline for the later extraction of the blinks.
The EAR score describes the ratio of eye width to height.
Hence, a fully closed eye is around 0.0, and a normal open eye is between 0.25 and 0.40 (each individual is different, and the camera angle has a slight impact). 

## EAR Score GUI - Start

`JeFaPaTo's` GUI is built up using a vertical tab system to distinguish between the tasks (facial feature extraction and blinking analysis).
To extract facial features like the `EAR score,` please select `Facial Feature Extraction` in the tab menu in the upper left corner of the GUI (the red arrow).
Please note that this is the default start view of `JeFaPaTo` after startup.
![00_Select_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/d8d8f473-a6b3-467e-ad2e-32401f497278)

## 0. GUI Overview

Before we start with the extraction of the `EAR score,` we will inform you about the general structure of the GUI and its components.
The components are grouped by utility and should help you find what you want.
In the image below, each area is highlighted by a `red` box with the appropriate number.

1. Video Preview
    * In this area, your video will be previewed during the analysis. This includes the entire frame, the bounding box for selecting the facial area (if you want to use this feature), and a preview of the face on the right side. The `EAR` lines will also be drawn on the face of the person.
    * You can also drag and drop your video into this area to load it automatically without using the loading button in the upper right corner of the GUI.
    * The video preview frame is updated continuously every 5th frame (default value). You can also change the value of `Update Delay` in `box 5`. So, as you know, this might freeze the GUI interactions during the extraction.

2. Feature Range Preview
    * This area shows you the extracted feature values during the video analysis.
    * The `EAR` scores are shown in `red` for the right eye and `blue` for the left eye.
    * All other features are still shown as `black` graphs.

3. Analysis Interaktion
    * With these three buttons, you can interact with the analysis.
    * The `Analyze` button starts the analysis with the currently selected features. Once you start this, the settings cannot be changed until completed.
    * The `Pause` button is only clickable once you start the analysis. It just stops on the current frame. If the analysis is paused, the button switches to `Continue` to continue the analysis.
    * The `Stop` button aborts the analysis but triggers the saving mechanism. If you have activated the auto-save feature (see box 5), the results are saved in the same folder as the video. A save dialog window will open if you don't have this setting activated.

4. Settings
    * This area contains all the settings for the video analysis.
    * You can rotate the frames from the video if the recording is in horizontal mode.
    * You can select specific `Facial Features` such as `EAR2D6`, `EAR3D6`, and different `landmarking` methods.
    * You can select specific blend shape features (based on the [mediapipe](https://developers.google.com/mediapipe) library of Google) to extract facial movements. Even though they belong also to facial features, we group them separately.

5. Additional Settings
   * With `Update Delay,` you can change how often the preview frame updates during the analysis. This is only a quality-of-life feature. **Please note** that a low value might freeze the GUI if your computer cannot handle *really* frequent updates.
   * If the `Auto-Save` checkbox is activated, the extraction results are automatically saved after processing. If not, `JeFaPaTo` will create a SaveFile Dialog for you to select the appropriate folder.
   * The `Use Bounding Box` checkbox tells `JeFaPaTo` to use the bounding box in the preview area (see red box 1) or not. This feature is helpful if you have a video with a smaller face than the recording area.
   * The `Auto find face` checkbox is a quality of life feature that automatically detects a single face in the video and aligns the bounding box in the preview area accordingly. 

![00_Overview_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/5c47a80c-c5e5-49fa-b35a-debb8156bb7d)

## 1. Loading/Selection of a video

Once you understand the basic overview of the GUI, let's start with the actual extraction of the EAR score.
For this tutorial, we use the `test_long.mp4` file in the [examples](https://github.com/cvjena/JeFaPaTo/tree/main/examples) folder. 
So please download the video and follow along 😄.

Once you have downloaded the video (or your own one), you can open the video either by dragging and dropping into the big area (see the image below) or using the `Open Video` button in the upper right corner of the GUI. In the opened window dialog, navigate to your video file.
After this, we are good to go for continuing.

Please note, currently, we support formats listed below (capitalization of the file suffix does not matter).
If your video is in a different format, try to convert it with [ffmpeg](https://ffmpeg.org/) or create a new issue so we can help you.
* .mp4
* .flv
* .ts
* .mts
* .avi
* .mov
* .wmv

![01_FileOpening_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/c03a401c-a17d-474f-880d-55f962f3943f)

## 2. The Video is loaded

After you follow one of the opening processes, your video should be visible (see the image below).
In the full preview (red box 1), you should see the full frame.
In the face preview (red box 2), you should only see the face area of the person you want to analyze.
If the `Auto face find` checkbox (see red box 3) is activated, the bounding box should already be aligned with the face. If the selection fails (for whatever reason), you can manually adjust the box's location using your mouse.
If the `Use Bounding Box` checkbox is selected, only the face preview area (see red box 2) extracts facial features. We recommend leaving this on, as most algorithms only work on the explicit face area.

![02_VideoOpened_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/81bb7940-b6ad-4d69-871f-b27e1947a6bc)

If your video was recorded vertically and still saved in a horizontal format, you can use the `Rotation` menu to update the frames accordingly (see highlighted area in the image below).
The frame and face preview should be updated accordingly.
In our case, this is not necessary. Select the `None` option in the `Rotation` menu.

![02_VideoOpened_Rotated_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/fa4ab1d1-b9da-4b27-833e-2d3151481db2)

## 3. Bounding Box Update

As mentioned before, the bounding box is useful for constraining the area of interest you want to analyze.
By default, we want to find the best facial region.
If you are unhappy with this selection, you can update the bonding box by moving it around and resizing it.
For the resizing operations, please use the markers around the bounding box edges and corners (see the image below).
We keep the default location for this example video.

![03_BoundingBox_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/c6a7626f-7b2a-4d1c-bd6f-1d3a957bfb80)

# Eye Blinking Extraction

[TODO]