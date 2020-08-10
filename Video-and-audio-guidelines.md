By design, the package will calculate variables from all the data that is inputted. For example, if an audio file starts with a little bit of silence, followed by a few seconds of speech, and then ends with a few more seconds of silence, then the package will provide measurements for the entirety of the audio file; not just the part with the speech. Naturally, this can lead to a lower signal-to-noise ratio, which one would want to avoid. Hence, for the best results, it is important that the data being inputted has undergone some sort of preprocessing before it is passed through the package. This page will try to (a) comment on what steps can be carried out to best prepare a file before it is processed and (b) make suggestions on how to _collect_ the data in the first place in case that is applicable to the user.

## What kind of video and audio can this package process?

First and foremost, for all video files, the filetype needs to be **.mp4**. For all audio files, the filetype needs to be **.wav**. Though there are several freely available online tools to convert file types quickly and easily, we advise that you be careful when using them given they do not guarantee data privacy and security. Instead, there are python packages available for file conversion. Future versions of this package may automatically convert files to the current filetype; for now, the user is responsible for doing so.

### For calculation of visual markers

To calculate any of the facial and/or movement markers, not just any video will suffice. There are some key points to consider:

* If for some frames of the video, the head is not pointing towards the camera, it is possible that no visual biomarker variables will be processed for that frame. Hence, it is recommended that most if not all of the video be of the face pointing towards the camera. To find out which frames in a video were or were not processed, go through the raw variable output and locate any nan entries: those are likely because there was no face detected in those frames. 

* There should only be one person shown throughout the video. If more than one head is present in any given frame of video, the package will get confused and only make measurements on one of the heads/faces, with no real way to determine which one of the heads is being used to make the measurements. Furthermore, even if one head is shown at a time but the same video contains more than one unique person, then the derived variable measurements will be disrupted in that they will be averaged for all faces shown, instead of just one.

* And lastly, be cognizant of the data quality. This includes ensuring that the face is close enough to the camera that individual features are distinguishable, that lighting is consistent across the face e.g. there are no strong shadows, etc. that are going across the face, which could affect the calculations. It is also important that the entirety of the face is in the frame, which can sometimes be an issue if the face is too close to the camera e.g. if the individual is recording on a smartphone front-facing camera and bring it close to the their face to speak.

![](https://github.com/AiCure/open_dbm/blob/master/images/Figure%20–%20Video%20and%20audio%20guidelines%2C%20calculation%20of%20visual%20markers.jpg)

### For calculation of audio markers

All of the following considerations apply to both audio that is part of a video or audio collected independently.

* If there is empty space at the beginning and end of an audio file, it is advised that the file is cropped at the head and the tail to ensure that the empty space does not contribute to downstream calculations. However, this does not mean that all empty space _during_ speech should be cropped out considering those pauses in speech may actually be biomarkers of health and functioning. However, if the user's audio file contains separate sections of speech, then it is recommended that the file is trimmed accordingly.

* Given the package will process variables from any audio that is inputted, that includes any background noise that may be part of the file. Background noise will lead to a lower signal-to-noise ratio for all audio marker calculations and should be minimized whenever possible. If an audio file has sustained background noise (e.g. a fan, a murmur in a room, it may be possible to use background noise removal tools to filter out such noise (e.g. check out the logmmse method). Future versions of this package may conduct such background noise removal automatically; in this version, the user is responsible for conducting it themselves.

## What if I'm going to be collecting my own video or audio?

In a situation where the user will be collecting their own data rather than processing a previously collected dataset, they have the opportunity to conduct the data collection in a way that ensures high signal-to-noise ratio when processing biomarker variables.

### When collecting video 
