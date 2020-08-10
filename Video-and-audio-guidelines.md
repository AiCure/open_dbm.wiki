By design, the package will calculate variables from all the data that is inputted. For example, if an audio file starts with a little bit of silence, followed by a few seconds of speech, and then ends with a few more seconds of silence, then the package will provide measurements for the entirety of the audio file; not just the part with the speech. Naturally, this can lead to a lower signal-to-noise ratio, which one would want to avoid. Hence, for the best results, it is important that the data being inputted has undergone some sort of preprocessing before it is passed through the package. This page will try to (a) comment on what steps can be carried out to best prepare a file before it is processed and (b) make suggestions on how to _collect_ the data in the first place in case that is applicable to the user.

## What kind of video and audio can this package process?

First and foremost, for all video files, the filetype needs to be **.mp4**. For all audio files, the filetype needs to be **.wav**. Though there are several freely available online tools to convert file types quickly and easily, we advise that you be careful when using them given they do not guarantee data privacy and security. Instead, there are python packages available for file conversion. Future versions of this package may automatically convert files to the current filetype; for now, the user is responsible for doing so.

### For calculation of visual markers

To calculate any of the facial and/or movement markers, not just any video will suffice. There are some key points to consider:

* If for some frames of the video, the head is not pointing towards the camera, it is possible that no visual biomarker variables will be processed for that frame. Hence, it is recommended that most if not all of the video be of the face pointing towards the camera. To find out which frames in a video were or were not processed, go through the raw variable output and locate any nan entries: those are likely because there was no face detected in those frames. 

* There should only be one person shown throughout the video. If more than one head is present in any given frame of video, the package will get confused and only make measurements on one of the heads/faces, with no real way to determine which one of the heads is being used to make the measurements. Furthermore, even if one head is shown at a time but the same video contains more than one unique person, then the derived variable measurements will be disrupted in that they will be averaged for all faces shown, instead of just one.

* And lastly, be cognizant of the data quality. This includes ensuring that the face is close enough to the camera that individual features are distinguishable, that lighting is consistent across the face e.g. there are no strong shadows, etc. that are going across the face, which could affect the calculations. It is also important that the entirety of the face is in the frame, which can sometimes be an issue if the face is too close to the camera e.g. if the individual is recording on a smartphone front-facing camera and bring it close to the their face to speak.

### For calculation of audio markers

All of the following considerations apply to both audio that is part of a video or audio collected independently.

* 