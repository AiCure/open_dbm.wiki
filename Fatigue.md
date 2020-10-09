There are a large set of signs and symptoms of fatigue that are observable and quantifiable based on visual and auditory information. 

Visual Signs of Fatigue: Signs of fatigue that are observable using visual information include changes in eye blink rate and duration, reduced muscular tone, increased yawning, reduced attention, slumped posture, increased negative affect. 

Auditory Signs of Fatigue: Signs that are observable in speech and voice include reduced pitch, increased monotonicity, reduced rate of speech, and increased negative affective words. 

### Facial activity

Fatigue is robustly related to changes in facial muscle activity including reduced facial muscle tone resulting in drooped eyes and jaw along with increased jaw opening due to yawning [1].  Jaw and facial muscle activity around the eyes and other regions of the face can be measured directly by tracking facial landmarks using computer vision mapping (Figure 1). Variability in these computer vision landmarks have demonstrated validation against traditional metrics of fatigue [2,3].

![](https://github.com/TadasBaltrusaitis/OpenFace/raw/master/imgs/landmark_scheme_68.png)

Figure 1: Facial landmarks superimposed on participant’s face using computer vision:


### Eye blink rate 

Increased eye blink rate and duration, including intermittent eye closures and partial closures are known markers of fatigue [4]. Eye blink is measured by modeling the convergence of facial landmark labels from the upper eye lid and lower eyelid on both sides of the face. These parameters are also measurable using computer vision facial landmark mapping and has been validated against traditional fatigue endpoints [5–7]. 

### Eye gaze

Eye gaze is often used as a marker of attention [8] which is highly correlated with functioning overall [9,10] and impaired in patients suffering from fatigue [11]. Attention based on eye gaze direction can be measured directly by tracking pupil landmark position during tasks that demand attention such as social and non-social scenes presented on a screen [12].

### Mood

Using computer vision for facial landmark labeling, we label the six primary emotions (fear, anger, disgust, sadness, happiness, and surprise) using the Facial Action Coding (FACS) system [13]. Counts of emotions are used as an index of mood where people with low mood consistent with depression demonstrate greater and more persistent sadness and other negative emotions (disgust, fear, anger). Mood has been shown to be decreased overall [14] and individuals with fatigue display increased negative emotion consistent with a profile similar to depression [15].

### Vocal energy

Multiple metrics of vocal energy and intensity are reduced in individuals when they are fatigued including a lack of variability (mono-loudness, mono-pitch) and reduced rate of speech in an automated manner [16].

### Patterns of movement

Due to overall decreased muscle tone, individuals demonstrate increased slouching marked by forward head tilt which can be measured directly through the use of computer vision dynamic longitudinal landmark measurement [3,17,18] 


***

1. Brach JS, VanSwearingen J. Measuring fatigue related to facial muscle function. Arch Phys Med Rehabil [Internet]. 1995 Oct [cited 2020 Oct 9];76(10):905–8. 
2. 	Busanello-Stella AR, Silva AMT da, Corrêa E. Research on fatigue in facial and jaw muscles: a review of the literature. Rev CEFAC [Internet]. 2014 Oct [cited 2020 Oct 9];16(5):1627–38. 
3. Raman KJ, Azman A, Arumugam V, Ibrahim SZ, Yogarayan S, Azli Abdullah MF, et al. Fatigue Monitoring Based on Yawning and Head Movement. In: 2018 6th International Conference on Information and Communication Technology (ICoICT) [Internet]. Bandung: IEEE; 2018 [cited 2020 Oct 9]. p. 343–7. 
4. Stern JA, Boyer D, Schroeder D. Blink Rate: A Possible Measure of Fatigue. Hum Factors J Hum Factors Ergon Soc [Internet]. 1994 Jun [cited 2020 Oct 9];36(2):285–97. 
5. Hsieh C-S, Tai C-C. AN IMPROVED AND PORTABLE EYE-BLINK DURATION DETECTION SYSTEM TO WARN OF DRIVER FATIGUE. Instrum Sci Technol [Internet]. 2013 Sep 3 [cited 2020 Oct 9];41(5):429–44. A
6. Caffier PP, Erdmann U, Ullsperger P. Experimental evaluation of eye-blink parameters as a drowsiness measure. Eur J Appl Physiol. 2003 May;89(3–4):319–25.
7. Maffei A, Angrilli A. Spontaneous eye blink rate: An index of dopaminergic component of sustained attention and fatigue. Int J Psychophysiol Off J Int Organ Psychophysiol. 2018;123:58–63.
8. Vickers JN. Advances in coupling perception and action: the quiet eye as a bidirectional link between gaze, attention, and action. Prog Brain Res. 2009;174:279–88.
9. McDonald E, Cope H, David A. Cognitive impairment in patients with chronic fatigue: a preliminary study. J Neurol Neurosurg Psychiatry [Internet]. 1993 Jul [cited 2020 Oct 9];56(7):812–5. 
10. Morgan JE, Ricker JH, editors. Textbook of Clinical Neuropsychology [Internet]. 2nd ed. 2nd edition. | New York, NY : Routledge, 2018.: Taylor & Francis; 2017 [cited 2020 Oct 9]. 
11. Joyce E, Blumenthal S, Wessely S. Memory, attention, and executive function in chronic fatigue syndrome. J Neurol Neurosurg Psychiatry [Internet]. 1996 May 1 [cited 2020 Oct 9];60(5):495–503. 
12. Birmingham E, Kingstone A. Human social attention. In: Progress in Brain Research [Internet]. Elsevier; 2009 [cited 2020 Oct 9]. p. 309–20. 
13. Ekman P, Rosenberg EL. What the Face RevealsBasic and Applied Studies of Spontaneous Expression Using the Facial Action Coding System (FACS) [Internet]. Oxford University Press; 2005 [cited 2020 Oct 9]. 
14. Boksem MAS, Meijman TF, Lorist MM. Mental fatigue, motivation and action monitoring. Biol Psychol. 2006 May;72(2):123–32.
15. Lobentanz IS, Asenbaum S, Vass K, Sauter C, Klösch G, Kollegger H, et al. Factors influencing quality of life in multiple sclerosis patients: disability, depressive mood, fatigue and sleep quality. Acta Neurol Scand. 2004 Jul;110(1):6–13.
16. de Vasconcelos CA, Vieira MN, Kecklund G, Yehia HC. Speech Analysis for Fatigue and Sleepiness Detection of a Pilot. Aerosp Med Hum Perform. 2019 Apr 1;90(4):415–8.
17. Liang X, Shi Y, Zhan X. Fatigue Driving Detection Based on Facial Features. In: Proceedings of the 6th International Conference on Information Technology: IoT and Smart City  - ICIT 2018 [Internet]. Hong Kong, Hong Kong: ACM Press; 2018 [cited 2020 Oct 9]. p. 173–8. 
18. van den Berg J. Sleepiness and head movements. Ind Health. 2006 Oct;44(4):564–76.
