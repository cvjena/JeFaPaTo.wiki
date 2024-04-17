This page contains an overview of the tutorials on how to use `JeFaPaTo.`
We focus on these tutorials to be short when using the GUI version of our tool.
After that, you should be able to use the tool on your own and can adapt the settings or workflow to your needs.

For now, we explain how to extract the EAR score and, afterward, the actual blinks from the time series.
All steps include annotated images with `red` boxes, arrows, or numbers to guide you through the UI and UX.
If you have any problem with something being unclear, please open an [issue](https://github.com/cvjena/JeFaPaTo/issues) so we can improve the wiki tutorials together for other users 😄 

# EAR Score Extraction

This first tutorial deals with the extraction of the [EAR score](https://vision.fe.uni-lj.si/cvww2016/proceedings/papers/05.pdf) based only on a video recording of a person.
This is the base baseline for the later extraction of the blinks.
The EAR score describes the ratio of eye width to height.
Hence, a fully closed eye is around 0.0, and a normal open eye is between 0.25 and 0.40 (each individual is different, and the camera angle has a slight impact). 

## EAR Score GUI - Start

`JeFaPaTo's` GUI is built up using a vertical tab system to distinguish between the tasks (facial feature extraction and blinking analysis).
To extract facial features like the `EAR score`, please select `Facial Feature Extraction` in the tab menu in the upper left corner of the GUI (the red arrow).
Please note that is the default start view of `JeFaPaTo` after startup.
![00_Select_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/d8d8f473-a6b3-467e-ad2e-32401f497278)


# Eye Blinking Extraction

[TODO]