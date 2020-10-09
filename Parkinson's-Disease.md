There are a large set of Parkinson’s Disease (PD) symptoms that are observable and
quantifiable based on visual and auditory information. This includes changes in mood, eye
blink rates, facial tremor, vocal tremor, asymmetric facial masking, and overall facial masking.

### Facial masking

Facial masking, or decreased facial muscle activity, is a core symptom of PD [1]. We assess
facial masking as variability in movement of facial landmarks captured on the patients face
(Figure 1). Facial masking is quantified longitudinally in response to treatment.

![](https://github.com/TadasBaltrusaitis/OpenFace/raw/master/imgs/landmark_scheme_68.png)

Figure 1: Facial landmarks superimposed on participant’s face using computer vision.

### Asymmetric masking

Asymmetric facial masking is a commonly observed symptom of PD [2]. We assess the bilateral discrepancies between the left and right sides of the face using facial landmarks as defined in Figure 1. The distance between landmarks on one side (left/right) of the face and the mirrored locations of their respective contralateral counterparts with respect to the facial medial axis is calculated, and used to quantify the asymmetry. For example, the distance is computed between landmark 45 in Figure 1 and the mirrored location of landmark 36 with respect to the facial medial axis. If facial landmarks are grouped into anatomical components, such as those relating to mouth and eyes, their respective asymmetry measurement can also be consolidated to provide a more holistic metric. Degrees of facial asymmetry may change as a consequence of diseases. Proper quantification of facial asymmetry may be used to monitor the progress of the symptoms.

### Eye blink rate

Decreased eye blink rate is a symptom in PD that is directly related to dopaminergic tone [3]. Eye blink is measured by modeling the convergence of facial landmark labels from the upper eye lid and lower eyelid on both sides of the face.

### Facial tremor

Facial tremor is a common and prodromal symptom in PD [4]. Facial tremor is quantified by variability in facial landmarks, primarily in the lip and jaw anatomical regions. 

### Mood

Using computer vision for facial landmark labeling, we label the six primary emotions (fear, anger, disgust, sadness, happiness, and surprise) using the Facial Action Coding (FACS) system [5]. Counts of emotions are used as an index of mood where people with low mood consistent with depression demonstrate greater and more persistent sadness and other negative emotions (disgust, fear, anger). 

### Vocal energy

Multiple metrics of vocal energy and intensity are reduced in patients with PD as is lack of variability (mono-loudness, mono-pitch). Importantly, reduced vocal energy is a prodromal symptom that intensifies with illness progression [6].

### Vocal tremor

Vocal tremor is a well characterized symptom of PD that emerges as the PD disease course progresses [6]. Vocal tremor is quantified as the variability in multiple acoustic features of speech. 

### Speech characteristics

Analysis of the speech content using both traditional measures and natural language processing has revealed characteristics of speech that are indicative of symptom severity of depressed mood [7–12]. These characteristics, which encompass the rate and sentiment of speech, the parts of speech used, and even the length of the pauses between words have been shown to be related to PD symptomatology. Through use of natural language processing, they can be quantified through digital assessments.

### Patterns of movement

Due to overall motor deficits, head movement has been shown to be slowed in patients with PD [13].

***

1. Simons G, Ellgring H, Smith Pasqualini M. Disturbance of spontaneous and posed facial expressions in Parkinson’s disease. Cogn Emot [Internet]. 2003 Jan [cited 2020 Oct 9];17(5):759–78. 
2. Kempster PA, Gibb WR, Stern GM, Lees AJ. Asymmetry of substantia nigra neuronal loss in Parkinson’s disease and its relevance to the mechanism of levodopa related motor fluctuations. J Neurol Neurosurg Psychiatry [Internet]. 1989 Jan [cited 2020 Oct 9];52(1):72–6. 
3. Karson CN. SPONTANEOUS EYE-BLINK RATES AND DOPAMINERGIC SYSTEMS. Brain [Internet]. 1983 [cited 2020 Oct 9];106(3):643–53. 
4. Weiner WJ. A Differential Diagnosis of Parkinsonism. :8.
5. Ekman P, Rosenberg EL. What the Face RevealsBasic and Applied Studies of Spontaneous Expression Using the Facial Action Coding System (FACS) [Internet]. Oxford University Press; 2005 [cited 2020 Oct 9]. 
6. Holmes RJ, Oates JM, Phyland DJ, Hughes AJ. Voice characteristics in the progression of Parkinson’s disease. Int J Lang Commun Disord [Internet]. 2000 [cited 2020 Oct 9];35(3):407–18. 
7. Crawford JR, Besson JAO, Parker DM, Sutherland KM, Keen PL. Estimation of premorbid intellectual status in depression. Br J Clin Psychol [Internet]. 1987 Nov [cited 2020 Oct 9];26(4):313–4. 
8. Rude S, Gortner E-M, Pennebaker J. Language use of depressed and depression-vulnerable college students. Cogn Emot [Internet]. 2004 Dec [cited 2020 Oct 9];18(8):1121–33. 
9. Jarrold W, Javitz HS, Krasnow R, Peintner B, Yeh E, Swan GE, et al. Depression and Self-Focused Language in Structured Interviews with Older Men. Psychol Rep [Internet]. 2011 Oct [cited 2020 Oct 9];109(2):686–700. 
10. Trifu RN, Iuliu Hatieganu University of Medicine and Pharmacy, Cluj-Napoca, Romania, nemes.bogdan@umfcluj.ro, Bodea-Hațegan C, Babes-Bolyai University, Cluj-Napoca, Romania, carolina.bodea@ubbluj.ro, Cozman D. Linguistic indicators of language in major depressive disorder (MDD). An evidence based research. J Evid-Based Psychother [Internet]. 2017 Mar 1 [cited 2020 Oct 9];17(1):105–28. 
11. Rude SS, Durham-Fowler JA, Baum ES, Rooney SB, Maestas KL. Self-report and Cognitive Processing Measures of Depressive Thinking Predict Subsequent Major Depressive Disorder. Cogn Ther Res [Internet]. 2010 Apr [cited 2020 Oct 9];34(2):107–15. 
12. Darby JK, Hollien H. Vocal and Speech Patterns of Depressive Patients. Folia Phoniatr Logop [Internet]. 1977 [cited 2020 Oct 9];29(4):279–91. 
13. White OB, Saint-Cyr JA, Tomlinson RD, Sharpe JA. OCULAR MOTOR DEFICITS IN PARKINSON’S DISEASE: III. COORDINATION OF EYE AND HEAD MOVEMENTS. Brain [Internet]. 1988 [cited 2020 Oct 9];111(1):115–29.