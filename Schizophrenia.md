Schizophrenia is characterized by distortions in thinking, perception, emotions, language, sense of self and behaviour. Behavioural characteristics of schizophrenia are generally categorized into positive (hallucinations, delusions) and negative (blunted affect, social avoidance) symptoms. Traditional clinical assessments are administered by a trained rater through patient observation [1,2]. OpenDBM captures these visual and auditory behaviors to calculate digital biomarkers indicative of schizophrenia symptom severity, which can be used to assess disease progression and treatment efficacy in clinical trials. An overview of digital biomarkers for schizophrenia calculated by OpenDBM along with the methods used is provided below. 

### Facial expressivity and mood

Patients with schizophrenia show blunted affect i.e. decreased expressivity in the face [3,4], a possible result of psychomotor retardation and changes in mood [5–8]. In addition to blunted affect, patients show increased expressivity of negative emotions both during free behavior and expressions evoked on cue [9–13]. Using a computer vision-based approach to the Facial Action Coding System [14–16], OpenDBM objectively quantifies facial expressivity and derives digital biomarkers of blunted affect and mood shown to reflect disease severity.

### Acoustic properties of voice 

Analysis of the voice of individuals with schizophrenia has revealed distinct acoustic properties that are indicative of schizophrenia severity [17,18]. These properties, recorded both during free speech and sustained vowel phonations, include loudness, fundamental and formant frequencies, jitter, and shimmer [19–21]. OpenDBM uses established digital signal processing tools [22] to measure properties of voice as biomarkers of schizophrenia that can be used to assess disease severity and treatment response. 

### Characteristics of speech

Observation of speech in individuals with schizophrenia has revealed measurable characteristics that are indicative of disease severity [23,24]. This includes speech characteristics such as the rate of speech, the length of pauses between words, lexical diversity, and the overall emotional valence of speech [25–29]. Note: The current version of OpenDBM does not transcribe speech or calculate NLP features but we're hoping future versions will.

### Patterns of movement 

Schizophrenia has been shown to be associated with changes in motor functioning [30,31]. Indeed, the use of tools such as wearables for proxy measurement of motor functioning is gaining popularity [32–34]. OpenDBM instead uses computer vision-based quantification of head movement and positioning [14,15] as proxies of motor functioning. These behaviors have existing support in the literature as having a direct relationship to symptom severity and can be used as digital biomarkers of schizophrenia [35–37].

***

1. 	Kay SR, Fiszbein A, Opler LA. The Positive and Negative Syndrome Scale (PANSS) for Schizophrenia. Schizophr Bull [Internet]. 1987 Jan 1 [cited 2020 Oct 8];13(2):261–76. 
2. 	Berendsen S, van der Veen NM, van Tricht MJ, de Haan L. Psychometric properties of the DSM-5 Clinician-Rated Dimensions of Psychosis Symptom Severity. Schizophr Res [Internet]. 2020 Feb 1 [cited 2020 Oct 8];216:416–21. 
3. 	Berenbaum H, Oltmanns TF. Emotional experience and expression in schizophrenia and depression. J Abnorm Psychol. 1992 Feb;101(1):37–44.
4. 	Henry JD, Green MJ, de Lucia A, Restuccia C, McDonald S, O’Donnell M. Emotion dysregulation in schizophrenia: reduced amplification of emotional expression is associated with emotional blunting. Schizophr Res. 2007 Sep;95(1–3):197–204.
5. 	Bervoets C, Docx L, Sabbe B, Vermeylen S, Bossche MJVD, Morsel A, et al. The nature of the relationship of psychomotor slowing with negative symptomatology in schizophrenia. Cognit Neuropsychiatry [Internet]. 2014 Jan 2 [cited 2020 May 29];19(1):36–46. 
6. 	Brébion G, Amador X, Smith M, Malaspina D, Sharif Z, Gorman JM. Depression, psychomotor retardation, negative symptoms, and memory in schizophrenia. Neuropsychiatry Neuropsychol Behav Neurol. 2000 Jul;13(3):177–83.
7. 	Maes M, Sirivichayakul S, Kanchanatawan B, Carvalho AF. In schizophrenia, psychomotor retardation is associated with executive and memory impairments, negative and psychotic symptoms, neurotoxic immune products and lower natural IgM to malondialdehyde. World J Biol Psychiatry Off J World Fed Soc Biol Psychiatry. 2020 Feb 7;1–19.
8. 	Winograd-Gurvich C, Fitzgerald PB, Georgiou-Karistianis N, Bradshaw JL, White OB. Negative symptoms: A review of schizophrenia, melancholic depression and Parkinson’s disease. Brain Res Bull [Internet]. 2006 Oct 16 [cited 2020 Apr 27];70(4):312–21. 
9. 	Mattes RM, Schneider F, Heimann H, Birbaumer N. Reduced emotional response of schizophrenic patients in remission during social interaction. Schizophr Res [Internet]. 1995 Nov 1 [cited 2020 Sep 2];17(3):249–55.
10. Mandal MK, Pandey R, Prasad AB. Facial expressions of emotions and schizophrenia: a review. Schizophr Bull. 1998;24(3):399–412.
11. Schwartz B, Rosse R, Veazey C, Deutsch S. Impaired motor skill learning in schizophrenia: implications for corticostriatal dysfunction. Biol Psychiatry. 1996;39(:241):8.
12. Kohler CG, Martin EA, Milonova M, Wang P, Verma R, Brensinger CM, et al. Dynamic evoked facial expressions of emotions in schizophrenia. Schizophr Res [Internet]. 2008 Oct [cited 2020 Sep 2];105(1–3):30–9. 
13. Kohler CG, Martin EA, Stolar N, Barrett FS, Verma R, Brensinger C, et al. Static posed and evoked facial expressions of emotions in schizophrenia. Schizophr Res [Internet]. 2008 Oct 1 [cited 2020 Sep 2];105(1):49–60.
14. Baltrusaitis T, Robinson P, Morency L-P. OpenFace: An open source facial behavior analysis toolkit. In: 2016 IEEE Winter Conference on Applications of Computer Vision (WACV) [Internet]. Lake Placid, NY, USA: IEEE; 2016 [cited 2020 May 29]. p. 1–10. 
15. Amos B, Ludwiczuk B, Satyanarayanan M. OpenFace: A general-purpose face recognition library with mobile applications. :20.
16. de Boer JN, van Hoogdalem M, Mandl RCW, Brummelman J, Voppel AE, Begemann MJH, et al. Language in schizophrenia: relation with diagnosis, symptomatology and white matter tracts. Npj Schizophr [Internet]. 2020 Apr 20 [cited 2020 Sep 2];6(1):1–10. 
17. Parola A, Simonsen A, Bliksted V, Fusaroli R. Voice patterns in schizophrenia: A systematic review and Bayesian meta-analysis. Schizophr Res. 2020 Feb;216:24–40.
18. Martínez-Sánchez F, Muela-Martínez JA, Cortés-Soto P, García Meilán JJ, Vera Ferrándiz JA, Egea Caparrós A, et al. Can the Acoustic Analysis of Expressive Prosody Discriminate Schizophrenia? Span J Psychol. 2015 Nov 2;18:E86.
19. Saxman JH, Burk KW. Speaking Fundamental Frequency and Rate Characteristics of Adult Female Schizophrenics. J Speech Hear Res [Internet]. 1968 Mar [cited 2020 Sep 2];11(1):194–203. 
20. Covington MA, Lunden SLA, Cristofaro SL, Wan CR, Bailey CT, Broussard B, et al. Phonetic measures of reduced tongue movement correlate with negative symptom severity in hospitalized patients with first-episode schizophrenia-spectrum disorders. Schizophr Res. 2012 Dec;142(1–3):93–5.
21. Kliper R, Portuguese S, Weinshall D. Prosodic Analysis of Speech and the Underlying Mental State. In: Serino S, Matic A, Giakoumis D, Lopez G, Cipresso P, editors. Pervasive Computing Paradigms for Mental Health [Internet]. Cham: Springer International Publishing; 2016 [cited 2020 Sep 2]. p. 52–62. (Communications in Computer and Information Science; vol. 604). 
22. Jadoul Y, Thompson B, de Boer B. Introducing Parselmouth: A Python interface to Praat. J Phon [Internet]. 2018 Nov [cited 2020 Apr 6];71:1–15.
23. Viher PV, Stegmayer K, Giezendanner S, Federspiel A, Bohlhalter S, Wiest R, et al. White matter correlates of the disorganized speech dimension in schizophrenia. Eur Arch Psychiatry Clin Neurosci [Internet]. 2018 Feb [cited 2020 Oct 8];268(1):99–104. 
24. Rapcan V, D’Arcy S, Yeap S, Afzal N, Thakore J, Reilly RB. Acoustic and temporal analysis of speech: A potential biomarker for schizophrenia. Med Eng Phys [Internet]. 2010 Nov [cited 2020 Oct 8];32(9):1074–9.
25. Cannizzaro MS, Cohen H, Rappard F, Snyder PJ. Bradyphrenia and Bradykinesia Both Contribute to Altered Speech in Schizophrenia: A Quantitative Acoustic Study. Cogn Behav Neurol [Internet]. 2005 Dec [cited 2020 Sep 2];18(4):206–210. 
26. Meier MH, Caspi A, Reichenberg A, Keefe RSE, Fisher HL, Harrington H, et al. Neuropsychological decline in schizophrenia from the premorbid to the postonset period: evidence from a population-representative longitudinal study. Am J Psychiatry. 2014 Jan;171(1):91–101.
27. Kayi ES, Diab M, Pauselli L, Compton M, Coppersmith G. Predictive Linguistic Features of Schizophrenia. ArXiv181009377 Cs [Internet]. 2018 Oct 22 [cited 2020 May 29];
28. Penn DL, Mueser KT, Spaulding W, Hope DA, Reed D. Information processing and social competence in chronic schizophrenia. Schizophr Bull. 1995;21(2):269–81.
29. Morrens M, Hulstijn W, Sabbe B. Psychomotor Slowing in Schizophrenia. Schizophr Bull [Internet]. 2007 Jul [cited 2020 Jun 22];33(4):1038–53. 
30. Ellegood J, Henkelman RM, Lerch JP. Neuroanatomical Assessment of the Integrin β3 Mouse Model Related to Autism and the Serotonin System Using High Resolution MRI. Front Psychiatry [Internet]. 2012 Apr 26 [cited 2020 Jun 22];3. 
31. Wee ZY, Yong SWL, Chew QH, Guan C, Lee TS, Sim K. Actigraphy studies and clinical and biobehavioural correlates in schizophrenia: a systematic review. J Neural Transm [Internet]. 2019 May [cited 2020 Oct 8];126(5):531–58. 
32. Kluge A, Kirschner M, Hager OM, Bischof M, Habermeyer B, Seifritz E, et al. Combining actigraphy, ecological momentary assessment and neuroimaging to study apathy in patients with schizophrenia. Schizophr Res [Internet]. 2018 May [cited 2020 Oct 8];195:176–82. 
33. Krane-Gartiser K, Henriksen TEG, Morken G, Vaaler AE, Fasmer OB. Motor activity patterns in acute schizophrenia and other psychotic disorders can be differentiated from bipolar mania and unipolar depression. Psychiatry Res [Internet]. 2018 Dec [cited 2020 Oct 8];270:418–25. 
34. Kupper Z, Ramseyer F, Hoffmann H, Kalbermatten S, Tschacher W. Video-based quantification of body movement during social interaction indicates the severity of negative symptoms in patients with schizophrenia. Schizophr Res [Internet]. 2010 Aug [cited 2020 Oct 8];121(1–3):90–100.
35. Yoo S-S, Choi B-G, Juh R, Pae C-U, Lee C-U. Head motion analysis during cognitive fMRI examination: application in patients with schizophrenia. Neurosci Res. 2005 Sep;53(1):84–90.
36. Walther S, Horn H, Razavi N, Koschorke P, Müller TJ, Strik W. Quantitative Motor Activity Differentiates Schizophrenia Subtypes. Neuropsychobiology [Internet]. 2009 [cited 2020 May 29];60(2):80–6. 
37. Jahn T, Cohen R, Hubmann W, Mohr F, Köhler I, Schlenker R, et al. The Brief Motor Scale (BMS) for the assessment of motor soft signs in schizophrenic psychoses and other psychiatric disorders. Psychiatry Res. 2006 Jun 15;142(2–3):177–89.
