Major Depressive Disorder is associated with heterogeneous symptomatology, which traditional clinical measures aim to quantify through observation of patient behavior [1-3]. Similarly, OpenDBM captures visual and auditory behavior to calculate digital biomarkers indicative of MDD symptom severity. An overview of MDD biomarkers calculated by OpenDBM and the methods used is provided below. These biomarkers can be used to assess MDD severity and treatment efficacy in clinical trials.

### Emotional expressivity and mood

Patients with MDD show decreased expressivity in the face [4,5], a possible result of psychomotor retardation and changes in mood [6-8]. Increased MDD severity is associated with decreased expressivity during both free behavior and expressions evoked on cue [9-13]. Using a computer vision-based approach to the Facial Action Coding System [14-16], OpenDBM objectively quantifies facial expressivity and derives digital biomarkers of mood that have been shown to reflect disease severity in patients with MDD.

### Acoustic properties of voice

Analysis of the voice of individuals with MDD has revealed distinct acoustic properties that are indicative of MDD severity [17-19]. These properties, recorded both during free speech and sustained vowel phonations, include loudness, fundamental frequency, jitter, shimmer, and harmonics-to-noise ratio [20-28]. OpenDBM uses established digital signal processing tools [29] to measure acoustic properties of voice as biomarkers of MDD that can be used to assess disease severity and treatment response.

### Characteristics of speech

Observation of speech of individuals with MDD has revealed measurable characteristics that are indicative of disease severity [30,31]. Established natural language processing tools can be used to transcribe and analyze speech from patient audio. This includes speech characteristics such as the rate of speech, parts of speech used, lexical diversity, pauses between words, and the overall sentiment of words spoken [32-41]. Each of these speech characteristics can be used as digital biomarkers of MDD. **Note:** The current version of OpenDBM does not transcribe speech or calculate NLP features but we're hoping future versions will.

Patterns of movement

MDD has been shown to be associated with changes in motor functioning [42-45]. Indeed, the use of digital tools such as wearables for proxy measurements of motor functioning is gaining popularity [46-48]. OpenDBM instead uses computer vision-based quantification of head movement and positioning [14-16] during active assessments as proxies of motor functioning. These behaviors have existing support in the literature as having a direct relationship to MDD severity and can be used as digital biomarkers of MDD [46-53]. 

***

1 - Müller, M. J., Himmerich, H., Kienzle, B., & Szegedi, A. (2003). Differentiating moderate and severe depression using the Montgomery–Åsberg depression rating scale (MADRS). Journal of affective disorders, 77(3), 255-260.

2 - Bagby, R. M., Ryder, A. G., Schuller, D. R., & Marshall, M. B. (2004). The Hamilton Depression Rating Scale: has the gold standard become a lead weight?. American Journal of Psychiatry, 161(12), 2163-2177.

3 - Kroenke, K., & Spitzer, R. L. (2002). The PHQ-9: a new depression diagnostic and severity measure. Psychiatric annals, 32(9), 509-515.
Bylsma, L. M., Morris, B. H., & Rottenberg, J. (2008). A meta-analysis of emotional reactivity in major depressive disorder. Clinical psychology review, 28(4), 676-691.

4 - Ekman, P., Matsumoto, D., & Friesen, W. V. (1997). Facial expression in affective disorders. What the face reveals: Basic and applied studies of spontaneous expression using the Facial Action Coding System (FACS), 2, 331-342.

5 - Buyukdura, J. S., McClintock, S. M., & Croarkin, P. E. (2011). Psychomotor retardation in depression: biological underpinnings, measurement, and treatment. Progress in Neuro-Psychopharmacology and Biological Psychiatry, 35(2), 395-409.

6 - Gehricke, J. G., & Shapiro, D. (2000). Reduced facial expression and social context in major depression: discrepancies between facial muscle activity and self-reported emotion. Psychiatry Research, 95(2), 157-167.

7 - Bennabi, D., Vandel, P., Papaxanthis, C., Pozzo, T., & Haffen, E. (2013). Psychomotor retardation in depression: a systematic review of diagnostic, pathophysiologic, and therapeutic implications. BioMed research international, 2013.
Gaebel, W., & Wölwer, W. (2004). Facial expressivity in the course of schizophrenia and depression. European archives of psychiatry and clinical neuroscience, 254(5), 335-342.

8 - Davies, H., Wolz, I., Leppanen, J., Fernandez-Aranda, F., Schmidt, U., & Tchanturia, K. (2016). Facial expression to emotional stimuli in non-psychotic disorders: A systematic review and meta-analysis. Neuroscience & Biobehavioral Reviews, 64, 252-271.

9 - Renneberg, B., Heyn, K., Gebhard, R., & Bachmann, S. (2005). Facial expression of emotions in borderline personality disorder and depression. Journal of behavior therapy and experimental psychiatry, 36(3), 183-196.

10 - Girard, J. M., Cohn, J. F., Mahoor, M. H., Mavadati, S., & Rosenwald, D. P. (2013, April). Social risk and depression: Evidence from manual and automatic facial expression analysis. In 2013 10th IEEE International Conference and Workshops on Automatic Face and Gesture Recognition (FG) (pp. 1-8). IEEE.

11 - Sloan, D. M., Strauss, M. E., Quirk, S. W., & Sajatovic, M. (1997). Subjective and expressive emotional responses in depression. Journal of affective disorders, 46(2), 135-141.

12 - Baltrušaitis, T., Robinson, P., & Morency, L. P. (2016, March). Openface: an open source facial behavior analysis toolkit. In 2016 IEEE Winter Conference on Applications of Computer Vision (WACV) (pp. 1-10). IEEE.

13 - Amos, B., Ludwiczuk, B., & Satyanarayanan, M. (2016). Openface: A general-purpose face recognition library with mobile applications. CMU School of Computer Science, 6, 2.

14 - Baltrusaitis, T., Zadeh, A., Lim, Y. C., & Morency, L. P. (2018, May). Openface 2.0: Facial behavior analysis toolkit. In 2018 13th IEEE International Conference on Automatic Face & Gesture Recognition (FG 2018) (pp. 59-66). IEEE.

15 - Mundt, J. C., Vogel, A. P., Feltner, D. E., & Lenderking, W. R. (2012). Vocal acoustic biomarkers of depression severity and treatment response. Biological psychiatry, 72(7), 580-587.

16 - Mundt, J. C., Snyder, P. J., Cannizzaro, M. S., Chappie, K., & Geralts, D. S. (2007). Voice acoustic measures of depression severity and treatment response collected via interactive voice response (IVR) technology. Journal of neurolinguistics, 20(1), 50-64.

17 - Quatieri, T. F., & Malyska, N. (2012). Vocal-source biomarkers for depression: A link to psychomotor activity. In Thirteenth Annual Conference of the International Speech Communication Association.

18 - Cummins, N., Sethu, V., Epps, J., Schnieder, S., & Krajewski, J. (2015). Analysis of acoustic space variability in speech affected by depression. Speech Communication, 75, 27-49.

19 - Nilsonne, Å., Sundberg, J., Ternström, S., & Askenfelt, A. (1988). Measuring the rate of change of voice fundamental frequency in fluent speech during mental depression. The Journal of the Acoustical Society of America, 83(2), 716-728.

20 - Breznitz, Z. (1992). Verbal indicators of depression. The Journal of general psychology, 119(4), 351-363.

21 - Porritt, L. L., Zinser, M. C., Bachorowski, J. A., & Kaplan, P. S. (2014). Depression diagnoses and fundamental frequency-based acoustic cues in maternal infant-directed speech. Language learning and development, 10(1), 51-67.

22 - Ozdas, A., Shiavi, R. G., Silverman, S. E., Silverman, M. K., & Wilkes, D. M. (2004). Investigation of vocal jitter and glottal flow spectrum as possible cues for depression and near-term suicidal risk. IEEE Transactions on Biomedical Engineering, 51(9), 1530-1540.

23 - Kiss, G., Tulics, M. G., Sztahó, D., Esposito, A., & Vicsi, K. (2016). Language independent detection possibilities of depression by speech. In Recent advances in nonlinear speech processing (pp. 103-114). Springer, Cham.

24 - Quatieri, T. F., & Malyska, N. (2012). Vocal-source biomarkers for depression: A link to psychomotor activity. In Thirteenth Annual Conference of the International Speech Communication Association.

25 - Asgari, M., Shafran, I., & Sheeber, L. B. (2014, September). Inferring clinical depression from speech and spoken utterances. In 2014 IEEE international workshop on Machine Learning for Signal Processing (MLSP) (pp. 1-5). IEEE.

26 - Hönig, F., Batliner, A., Nöth, E., Schnieder, S., & Krajewski, J. (2014). Automatic modelling of depressed speech: relevant features and relevance of gender. In Fifteenth Annual Conference of the International Speech Communication Association.

27 - Jadoul, Y., Thompson, B., & De Boer, B. (2018). Introducing parselmouth: A python interface to praat. Journal of Phonetics, 71, 1-15.

28 - Cummins, N., Scherer, S., Krajewski, J., Schnieder, S., Epps, J., & Quatieri, T. F. (2015). A review of depression and suicide risk assessment using speech analysis. Speech Communication, 71, 10-49.

29 - Low, L. S. A., Maddage, N. C., Lech, M., Sheeber, L. B., & Allen, N. B. (2010). Detection of clinical depression in adolescents’ speech during family interactions. IEEE Transactions on Biomedical Engineering, 58(3), 574-586.

30 - Marge, M., Banerjee, S., & Rudnicky, A. I. (2010, March). Using the Amazon Mechanical Turk for transcription of spoken language. In 2010 IEEE International Conference on Acoustics, Speech and Signal Processing (pp. 5270-5273). IEEE.

31 - Calvo, R. A., Milne, D. N., Hussain, M. S., & Christensen, H. (2017). Natural language processing in mental health applications using non-clinical texts. Natural Language Engineering, 23(5), 649-685.

32 - Mowery, D., Smith, H. A., Cheney, T., Bryan, C., & Conway, M. (2016). Identifying depression-related tweets from Twitter for public health monitoring. Online Journal of Public Health Informatics, 8(1).

33 - Sturim, D., Torres-Carrasquillo, P. A., Quatieri, T. F., Malyska, N., & McCree, A. (2011). Automatic detection of depression in speech using gaussian mixture modeling with factor analysis. In Twelfth Annual Conference of the International Speech Communication Association.

34 - McNally, R. J., Otto, M. W., & Hornig, C. D. (2001). The voice of emotional memory: content-filtered speech in panic disorder, social phobia, and major depressive disorder. Behaviour research and therapy, 39(11), 1329-1337.

35 - Alghowinem, S., Goecke, R., Wagner, M., Epps, J., Breakspear, M., & Parker, G. (2013, May). Detecting depression: a comparison between spontaneous and read speech. In 2013 IEEE International Conference on Acoustics, Speech and Signal Processing (pp. 7547-7551). IEEE.

36 - Cummins, N., Scherer, S., Krajewski, J., Schnieder, S., Epps, J., & Quatieri, T. F. (2015). A review of depression and suicide risk assessment using speech analysis. Speech Communication, 71, 10-49.

37 - Cummins, N., Epps, J., Breakspear, M., & Goecke, R. (2011). An investigation of depressed speech detection: Features and normalization. In Twelfth Annual Conference of the International Speech Communication Association.

38 - Nilsonne, A. (1988). Speech characteristics as indicators of depressive illness. Acta Psychiatrica Scandinavica, 77(3), 253-263.

39 - Nilsonne, Å. (1987). Acoustic analysis of speech variables during depression and after improvement. Acta Psychiatrica Scandinavica, 76(3), 235-245.

40 - Volkers, A. C., Tulen, J. H., van den Broek, W. W., Bruijn, J. A., Passchier, J., & Pepplinkhuizen, L. (2003). Motor activity and autonomic cardiac functioning in major depressive disorder. Journal of Affective Disorders, 76(1-3), 23-30.

41 - Bracht, T., Federspiel, A., Schnell, S., Horn, H., Höfle, O., Wiest, R., ... & Walther, S. (2012). Cortico-cortical white matter motor pathway microstructure is related to psychomotor retardation in major depressive disorder. PloS one, 7(12).

42 - Schrijvers, D., De Bruijn, E. R., Maas, Y., De Grave, C., Sabbe, B. G., & Hulstijn, W. (2008). Action monitoring in major depressive disorder with psychomotor retardation. Cortex, 44(5), 569-579.

43 - Lemke, M. R., Puhl, P., Koethe, N., & Winkler, T. (1999). Psychomotor retardation and anhedonia in depression. Acta Psychiatrica Scandinavica, 99(4), 252-256.

44 - Cook, J. D., Prairie, M. L., & Plante, D. T. (2017). Utility of the Fitbit Flex to evaluate sleep in major depressive disorder: a comparison against polysomnography and wrist-worn actigraphy. Journal of affective disorders, 217, 299-305.

45 - Gershon, A., Ram, N., Johnson, S. L., Harvey, A. G., & Zeitzer, J. M. (2016). Daily actigraphy profiles distinguish depressive and interepisode states in bipolar disorder. Clinical Psychological Science, 4(4), 641-650.

46 - Nishida, M., Kikuchi, S., Nisijima, K., & Suda, S. (2017). Actigraphy in patients with major depressive disorder undergoing repetitive transcranial magnetic stimulation: an open label pilot study. The journal of ECT, 33(1), 36-42.

47 - Bhatia, S., Goecke, R., Hammal, Z., & Cohn, J. F. (2019, May). Automated Measurement of Head Movement Synchrony during Dyadic Depression Severity Interviews. In 2019 14th IEEE International Conference on Automatic Face & Gesture Recognition (FG 2019) (pp. 1-8). IEEE.

48 - Dibeklioğlu, H., Hammal, Z., & Cohn, J. F. (2017). Dynamic multimodal measurement of depression severity using deep autoencoding. IEEE journal of biomedical and health informatics, 22(2), 525-536.

49 - Anis, K., Zakia, H., Mohamed, D., & Jeffrey, C. (2018, May). Detecting depression severity by interpretable representations of motion dynamics. In 2018 13th IEEE International Conference on Automatic Face & Gesture Recognition (FG 2018) (pp. 739-745). IEEE.

50 - Shah, Z. S., Sidorov, K., & Marshall, D. (2017, August). Psychomotor cues for depression screening. In 2017 22nd International Conference on Digital Signal Processing (DSP) (pp. 1-5). IEEE.

51 - Syed, Z. S., Sidorov, K., & Marshall, D. (2017, October). Depression severity prediction based on biomarkers of psychomotor retardation. In Proceedings of the 7th Annual Workshop on Audio/Visual Emotion Challenge (pp. 37-43).