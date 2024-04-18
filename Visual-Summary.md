Here we will give short overview on how to read the visual summary (see the image below).
The basic idea is to inform the user about how the blinking behaves throughout the video.
This might vary depending on your recording session and camera setup.
Therefore it understanding this plot is valueable and could create a lot of insights.

1. Blinking Difference:
   * This is the main area of the plot where all matched blinks (black dots) are shown.
   * The x-axis is the video time, with vertical line marking each minute.
   * The y-axis is the difference in `ms` as the recording time in FPS (see `arrow 4`)
   * If the right eye was before the left eye a blink will be shown in the `red` area and vice versa.
   * As shown in the legend (`arrow 5`) we plot the rolling mean along five consequtive blinks as blue line, and the standard deviation around the graph.
   * on the right y-axis we show the mean blink difference value and the computed deviations in $\sigma$ steps (see `arrow 6`). 

2. Histograms of Blinks per Minute
   * This plot is axis-aligned with the lower plot os simple show how many blinks in each indivdiual minute happend.
   * Therefore we can see if the blink frequency changes throughout the video

3. Histogramm of Blink Difference
   * Aligned with the right y-axis of the main plot, we show here in which deviations a single blinks lands.
   * This plot summarizes the blink difference deviations over the whole video.
   * In this given example, we see a the shape of a normal distribution.
   * This might be different for example for patients with facial palsy.  

![visual_summary_anno](https://github.com/cvjena/JeFaPaTo/assets/13612390/7a3315cc-ea7e-47ad-8a23-c15dfc28d618)
