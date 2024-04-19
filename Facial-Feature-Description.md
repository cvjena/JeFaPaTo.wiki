Here, we will briefly list the facial features used, their computation, their ranges, and how to interpret them.

# Eye-Aspect-Ratio (EAR) Score

* **Definition**: EAR (eye-aspect-ratio) is a measure used in facial technology to assess the openness or closure of the eyes in an image or video.
  
* **Calculation**: It is calculated by comparing the ratio of the distance between specific landmarks on the eye (six in our case; see image below), typically the inner corner, outer corner, and the highest point of the eyelid, to the distance between the same landmarks on a closed eye.
  
* **Purpose**: EAR is often employed in various applications such as drowsiness detection, fatigue levels monitoring, alertness assessment, or medical applications regarding eye health.
  
* **Range**: A higher EAR value indicates open eyes, while a lower value suggests closed or partially closed eyes. Most of the values in the range of [0,1] are possible.
 
* **Limitations**: While EAR can be a useful metric, especially due to its distance invariance, factors like rotation can affect its measurements.

![ear_landmarks_2](https://github.com/cvjena/JeFaPaTo/assets/13612390/2518e4b5-419a-4300-b3bc-919afd144211)

# Landmarks

# Blendshapes

# Eye Blink