# Precision Phenotyping Guide

TLDR: You should care about this if you are interested in developing insights into the neurobiological correlates of behaviour. Jeg’s wonderful paper _[Precision behavioral phenotyping as a strategy for uncovering the biological correlates of psychopathology](https://doi.org/10.1038%2Fs44220-023-00057-5)_ is essential reading, as this document will only go into some of the basics around this topic.

Research psychiatry has a measurement problem, and there is good reason to believe that this is (in part) driving the replication crisis in biological psychiatry. The literature has typically previously focused on relating neurobiological measures to simple sum scores (e.g. of the GAD7) or DSM/ICD diagnostics. I discuss issues with these approaches below. As neuroscientists, we often spend much of our time purifying our neurobiological data through complex computational pipelines. However, the effect this has on our study conclusions will not be as robust as it could but if we also pay attention to purifying our behavioural measures.

$$Observed \ Scores = True \ Score + Error$$

This (brief) guide has been put together to help you with your behavioural measurement precision. I will run through issues that you should be aware of, and some research packages to help you on your quest for precise measurement (e.g., unidimensionality, reliability, validity, and IRT).

## Previous Approach 1: Use of DSM Diagnoses in Biological Psychiatry Research + Special Mention on Case-Control Studies

Traditional psychiatric nosology faces several criticisms related to disorder operationalisation: 

- Conceptualisation of disorders on the basis symptoms rather than underlying pathophysiology (Maung, 2016; Saxe et al., 2022)
- High variability in symptom profiles among patients with the same diagnosis (heterogeneity problem) (Feczko et al., 2019)
- Significant overlap in symptoms of different disorders (comorbidity problem) (Krueger & Markon, 2006)
- Binarisation of mental health despite evidence of its dimensional nature (Haslam et al., 2012; Markon et al., 2011).

Given these empirical criticisms, **it is unreasonable to view DSM/ICD constructs as valid entities. How can we understand the underlying pathophysiology of a psychiatric construct which is improperly operationalised to begin with**?

Many previous studies have used case-control paradigms in their research, which relates to this issue. On top of the issues already stipulated above, this approach assumes that case-control groupings are relatively homogenous (an unreasonable assumption; see dot point 2 above) and that psychiatric entities are binary states (see dot point 3).

## Previous Approach 1: Use of Simple Instrument Score Sums
Another common approach is to simply correlate neurobiological measurements with the simple score sums of some psychiatric tool (e.g. the GAD7). While this approach does not assume psychiatric entities to be binary, it does assume that the measure is relatively error-free and an accurate means of phenotyping. We know this to be an incorrect assumption – mental health is incredibly multi-faceted, and instrument construct validity can vary sample to sample.

Furthermore, due to the comorbidity problem (point 3 above), scores according to one or only a few measures ignores empirical literature suggesting that supposedly isolatable psychiatric constructs are nested together in a hierarchy, and thus interrelated. Thus, the use of only one instrument will not allow you to situate the empirical entity within a broader context of mental ill health, introducing confounding – a lack of phenotypic precision.

Continuing with our example of the GAD7, if the study is a community sample, much of the sample may not report any anxious symptoms – but still differ at more adaptive ends of a continuum of anxious psychopathology (i.e. ranging from resilience to anxiety). Thus, how valid the instrument/score sum is may be dependent on psychopathology severity (i.e. due to floor effects). In psychological research, datasets often show zero inflation, where most participants exhibit no symptoms. This can influence results in factor analysis and network analyses – zero inflation can artefactually drive positive correlations where none may exist. This prompts the question: are significant findings mere artifacts of analysis procedures, or genuine phenomena? 

In the ideal scenario:

- Your data will be based on continuous measures
- The project will measure mental health across a wide range of mental health presentations
- For each mental ill health construct, you have some measure which estimates the “opposite” to prevent issues with floor effects (which may be particularly pronounced in community samples; e.g. anxiety vs resilience).

You may have data in which continuous measures of psychopathology have been collected (e.g., via the CAT-PD or CBCL). There are several checks you should do for this data:

1. **Check for missing data patterns.** This will determine whether you can impute (e.g. MCAR, MNAR, MAR). Imputing or deleting missing data in inappropriate circumstances (per MCAR tests) can result in further biasing estimates downstream (when data is missing systematically). For example, it may result in further undersampling of an already undersampled group.

2. **Check for sample heterogeneity using Latent Profile or Latent Class Analysis.** You may find that, statistically, it seems as though the sample of interest is comprised of distinct subsamples of individuals who have different response patterns. For example, you may find something like the following for a sample severe in psychosis severity:\
\
$$Class \ 1 \ Psychosis=High \ Visual \ Hallucinations+Low \ Auditory \ Hallucinations+High \ Negative \ symptoms$$\
$$Class \ 2 \ Psychosis=Low \ Visual \ Hallucinations+High \ Auditory \ Hallucinations+High \ Negative \ symptoms$$\
\
The neural pathophysiology may differ according to group membership here. I would contend that assuming otherwise would not necessarily be good practice – and that substantive analyses would involve checking for group differences according to the dependent variable – as the pattern of results may vary according to group membership. In the case of found hidden mixtures, it would be inappropriate to use a simple score sum methods – this would assume that the sample belongs to the same population.\
\
Mixture modelling can be prone to overfitting issues, in which case, the classes empirically sourced do not actually represent a meaningful stratification of the data. Traditional mixture modelling assumes that the observed data is due to a superposition of mixes of gaussian distributions. The existence of hidden mixtures may be empirically erroneously suggested due to data non-normality (statistical artefact). One can avoid this issue by use of mixture models which do not assume normal distributions of the hidden mixtures (e.g. t distributions). It can also be fruitful to clarify whether the classes differ (e.g. in terms of covariates) to assist in determining whether the mixtures represent a meaningful stratification. 

3. **Check reliability (and validity!) for the subscales.** Reliability refers to participant rating consistency across subscale items. A lack of consistency means that the subscale is actually not converging on a consistent estimate of the latent construct.\
\
Validity in the sense I am referring to here refers to whether the subscale/instrument converges onto only the number of factors/components originally stipulated by the instrument developers, and that the pattern of loadings is consistent with what was found during instrument development (factor structure validity). For example, if an instrument has a subscale for depression, which is made of a set of constituent items, then for the depression subscale to be valid, the items for the depression subscale should converge to estimate only one latent factor with dimensionality reduction techniques.\
\
Reliability and validity go hand in hand. Studies have historically used Cronbach’s Alpha to measure reliability, but McDonald’s Omega w is a better indication of reliability (it is more consistent with the definition of reliability; consistency of scoring across some common construct. Cronbach’s alpha may still indicate reliability even if the construct is not unidimensional – and is hence a crude measure of instrument-construct reliability).\
\
A lack of unidimensionality may reflect large measurement error, or that the instrument subscale is measuring multiple factors. Ideally, your subscales will be \
a. unidimensional; and \
b. reliable according to Omega.\
\
If the subscale is not unidimensional, you may need to change estimators (e.g., change ML to MLR or Bayes) and/or increase iterations. However, it could also be that the instrument is measuring more than one factor in your sample; in which case, you will need to split the factor into 2+ factors using exploratory factor analysis, or EFA – but beware of overfitting. A lack of unidimensional model convergence may also reflect sample heterogeneity – in which case, mixture modelling will need to be employed, and you may need to report Cronbach’s rather than Omega. A lack of reliability may mean you need to dispose of the subscale altogether. **Always check that reverse coded items have been re-reversed prior to testing for reliability**.

4. **Further construct validity checks.** In some circumstances (e.g., IDAS-II, ESI-bf), the factors are distributed in a hierarchical manner – subscales are used to estimate factors higher up in a hierarchy. In this case, if it is appropriate for your research question, it is best practice to attempt to replicate the overall factor structure originally stipulated.

## Next steps
Now that you have determined that the data is valid and reliable (either that, or you have estimated a meaningful and stable structure using EFA yourself), what do you do? There are a couple of approaches available to you.

- Use Item Response Theory analysis to select the most informative items underpinning the latent construct: IRT gives item level estimates which describe which sets of items are best for collecting a robust and consistent levels of information across all levels of latent trait severity, and also provides estimates of which items are best at discriminating between latent trait severity. This information can be used to remove items which are adding noise to our latent trait estimates – so we get “cleaner” estimates of behaviour robust across all levels of the latent trait.
 
- (With or without having done IRT) re-estimate the latent factors within a measurement model, and then use the mathematically inferred factor for further analysis within the same statistical model:\
$$DepressionFactor = ~item1+item2+item3$$\
$$NumberHospitalisations ~ DepressionFactor +⋯\dots$$\
This has the advantage of using a purified estimate of the latent factor, because it is estimated on the basis of the common variance between items (which we know, from previous analysis, converge onto one factor) such that item level error terms are thought to effectively be sloughed off (which is why this method may lead to “cleaner” estimates than using a simple score sum – even if the factor has been found to be unidimensional in either case).\
\
The downside of this approach is that this technique seems to only be available in structural equation modelling. In which case…

- Use score sums: hey, if you have done all of the checks and reported them, then this may be your best bet. You run into issues, though, if the latent trait you want to use for analysis is mathematically estimated – e.g. a higher order factor (like the p factor) – for which instruments tend to not provide an estimate for, and thus need to be empirically estimated.\
\
One could estimate casewise latent trait estimates using statistical software (i.e. an individual numerical estimate of person X’s p Factor score) – but beware of the issue of factor indeterminacy – the issue whereby there is a huge range of equally plausible values an individual could have for the factor given their original data and the factor solution. This method introduces error, but may be difficult to avoid, depending on the research question. If the factor structure is estimated using an orthogonal solution, particularly PCA, this is not controversial. Factor indeterminacy only applies to oblique dimension reduction strategies.

- Consult a psychometrics wiz :-)

## HiTOP
In NSB, a lot of us love the Hierarchical Taxonomy of Psychopathology (HiTOP). 

The Hierarchical Taxonomy of Psychopathology (HiTOP) is a data-driven, dimensional approach to mental illness classification, proposed as an alternative to traditional categorical systems like the DSM and ICD (Kotov et al., 2017). HiTOP organizes specific symptoms, such as lack of motivation and restlessness, into a hierarchy beneath broader psychopathology types like externalizing and internalizing spectra, ultimately culminating in a general p-factor. This structure can be formed using either a top-down or bottom-up approach (Forbes et al., 2021; Achenbach, 2020). For example, one can use strategies such as bi-factor modelling, higher order factor modelling, or the bass-ackwerds approach.

- Bi factor modelling involves pulling out a general factor (superordinate factor) from a set of items, before extracting additional factors in a second stage of the analysis using the variance left over after extracting the superordinate factor. This can be done exploratorily or in a confirmatory way.
	- The superordinate factor will not relate to the factors extracted in the second stage
	- Whether or not to freely estimate relationships between the factors in the second stage is debated
- Higher order factor modelling involves pulling out a set of factors from items, then using those factors as constituents for factors higher up in a hierarchical model. This can be done exploratorily or in a confirmatory way.
- The bass-ackwerds approach involves iterative PCA of the original data. Oblique methods (factor analysis) can also be used, but tends to result in Heywood cases (impossible estimates). One should limit hierarchy depth according to the number of PCs suggested in standard exploratory factor analysis heuristics, as the approach does not result in a hierarchical model in the traditional sense:
	- 1st: Extract 1 PC from the original data, save component scores
	- 2nd: Extract 2PCs from the original data, save component scores, and test associations with the PC score from the first stage
	- 3rd: Extract 3PCs from the original data, save component scores, and test associations with the PC scores from the second stage…

HiTOP addresses the issues with the DSM and other means of psychiatric construct estimation by organizing symptoms into homogenous constructs and modeling them as continuous traits, avoiding arbitrary thresholds (Kotov et al., 2021).

HiTOP's comprehensive structure benefits researchers by enabling investigations at varying levels of specificity and across the full spectrum of symptom severity, from clinical to non-clinical. This approach improves the identification of covariation with neurobiological variables due to higher variance in dimensional psychopathology phenotypes (Tiego et al., 2023).
