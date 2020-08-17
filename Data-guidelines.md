By design, the code quantifies variables from all data that is inputted. This page outlines considerations and guidelines surrounding the data that is processed using the code and how to ensure a high signal-to-noise ratio.

For all video files, the filetype must be **.mp4**. For all audio files, the filetype must be **.wav**. Though there are several freely available online tools to convert file types quickly and easily, we advise that you be careful when using them given they do not guarantee data privacy and security. Instead, there are python packages available for local file conversion. Future versions of this package may automatically convert files to the current filetype; for now, the user is responsible for doing so prior to using the package.

## Video guidelines

Some key points to consider regarding video that is processed using this package: 

* If for some frames of the video, the head is not pointing towards the camera, it is possible that no visual biomarker variables will be processed for those frames. Hence, it is recommended that most if not all of the video be of the face pointing towards the camera. To find out which frames in a video were or were not processed, go through the raw variable output and locate any nan entries: those are likely because there was no face detected in those frames. 

* Each video should be unique to one person. If more than one person is present in any given frame of video, the package will get confused and only make measurements on one of the heads/faces, with no real way to determine which one of the individuals is being used to make the measurements. Furthermore, even if one head is shown at a time but the same video contains more than one unique person, then the derived variable measurements will be disrupted in that they will be averaged for all faces shown, instead of limiting calculations to a unique face.

* Please be cognizant of the data quality. This includes ensuring that the face is close enough to the camera that individual features are distinguishable, that lighting is consistent across the face e.g. there are no strong shadows, etc. that are going across the face, which could affect the calculations. It is also important that the entirety of the face is in the frame, which can sometimes be an issue if the face is too close to the camera e.g. if the individual is recording on a smartphone front-facing camera and bring it close to the their face to speak.

![](https://github.com/AiCure/open_dbm/blob/master/images/Figure%20–%20Video%20and%20audio%20guidelines%2C%20calculation%20of%20visual%20markers.jpg)

## Audio guidelines

All of the following considerations apply to both audio that is part of a video or audio collected independently.

* If there is empty space at the beginning and end of an audio file, it is advised that the file is cropped at the head and the tail to ensure that the empty space does not contribute to downstream calculations. However, this does not mean that all empty space _during_ speech should be cropped out considering those pauses in speech may actually be biomarkers of health and functioning. However, if the user's audio file contains separate sections of speech, then it is recommended that the file is trimmed accordingly.

* Given the package will process variables from any audio that is inputted, that includes any background noise that may be part of the file. Background noise will lead to a lower signal-to-noise ratio for all audio marker calculations and should be minimized whenever possible. If an audio file has sustained background noise (e.g. a fan, a murmur in a room, it may be possible to use background noise removal tools to filter out such noise (e.g. check out the logmmse method). Future versions of this package may conduct such background noise removal automatically; in this version, the user is responsible for conducting it themselves.

## Behavior considerations

For some biomarkers, the type of behavior the subject is participating in is critical to the measurement e.g. measuring emotion during spontaneous behavior vs. evoked expressions or quantifying fundamental frequency of voice during free speech vs. sustained vowel sounds. 

When collecting data, the user must be cognizant of the kind of behavior elicited by the subject. It is not advisable to calculate biomarkers from a single file where multiple behaviors are being elicited as the package will derive biomarkers from all behaviors together. The user of the package is responsible for splitting videos according to behavior (e.g. spontaneous behavior vs. evoked expression) and distinguishing the resulting biomarkers as being measured during different behaviors.