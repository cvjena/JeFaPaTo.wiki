Here, we will briefly list the facial features used, their computation, their ranges, and how to interpret them.

# Eye-Aspect-Ratio (EAR) Score

* **Definition**: EAR (eye-aspect-ratio) is a measure used in facial technology to assess the openness or closure of the eyes in an image or video.

* **Calculation**: It is calculated by comparing the ratio of the distance between specific landmarks on the eye (six in our case; see image below), typically the inner corner, outer corner, and the highest point of the eyelid, to the distance between the same landmarks on a closed eye.
  
* **Purpose**: EAR is often employed in various applications such as drowsiness detection, fatigue levels monitoring, alertness assessment, or medical applications regarding eye health.
  
* **Range**: A higher EAR value indicates open eyes, while a lower value suggests closed or partially closed eyes. Most of the values in the range of [0,1] are possible.
 
* **Limitations**: While EAR can be a useful metric, especially due to its distance invariance, factors like rotation can affect its measurements.

![ear_landmarks_2](https://github.com/cvjena/JeFaPaTo/assets/13612390/2518e4b5-419a-4300-b3bc-919afd144211)

# Landmarks - MediaPipe

* **Overview**: We use [MediaPipe](https://developers.google.com/mediapipe) to predict 478 facial landmarks in videos

* **Landmarks**: The facial landmarks consist of 478 defined points. We use six per eye to describe the EAR score. Therefore, we provide the EAR2D6 feature, which leverages only 2D information, and EAR3D6, which also utilizes the monocular depth estimation capabilities.

* **Accuracy and Fairness**: The face model was trained on roughly 1700 samples and has high accuracy during [Geographical Evaluation](https://storage.googleapis.com/mediapipe-assets/Model%20Card%20MediaPipe%20Face%20Mesh%20V2.pdf). Therefore, `JeFaPaTo` should perform well as well in the same geographical regions. We would like to refer to the following quote from the link model card:
    > Observed discrepancy across different genders and skin tones is less than one defined in our fairness criteria. We therefore consider the model performing well across groups.

* **Monocular Depth**: MediaPipe also enables monocular facial depth estimation. We offer the `EAR3D6` feature, which performs similarly to the `EAR2D6` feature.



# Blendshapes - Mediapipe

# Eye Blink