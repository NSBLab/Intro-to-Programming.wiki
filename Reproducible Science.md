Reproducibility is a major concern in modern science, and there is somewhat of a crisis at the moment following several high-profile reports indicating that most studies are likely false and that many published results cannot be reproduced. There are many reasons for this crisis. Chief among these are:

1. The use of small samples with low statistical power, which can increase the chance of false findings for several reasons (discussed in the material below)
2. p-hacking; i.e., running every possible analysis to find a result with p<.05, and then reporting that result. Naturally this results in a massive multiple comparisons problem and means that the ‘significant’ results is likely false
3. distorted incentives for scientists; i.e., the publish or perish culture; emphasis of prestige journals on nice, clean stories; reduce emphasis on methodological detail in these journals and so on.
    

In response to these trends there is a growing movement to promote reproducible science, and there are some simple things that you can do to ensure your results are **robust**.
1. Independent validation. There is now a large number of open MRI datasets that can allow you to replicate (most) results in an independent sample. It is worth thinking about incorporating these datasets as replication sets in your own work. Examples include:
    
    - 1000 connectomes project/INDI: [http://fcon_1000.projects.nitrc.org](http://fcon_1000.projects.nitrc.org/)
        
    - Human connectome project: [http://www.humanconnectome.org](http://www.humanconnectome.org/)
        
    - Open fMRI: [https://openfmri.org](https://openfmri.org/)
        
    - Oasis: [http://www.oasis-brains.org](http://www.oasis-brains.org/)
        
    - ADNI: [http://adni.loni.usc.edu](http://adni.loni.usc.edu/)
        
    - UK biobank: [http://www.ukbiobank.ac.uk](http://www.ukbiobank.ac.uk/)
        
    - NYU paediatric MRI biobank: [The healthy brain network](https://www.nature.com/articles/sdata2017181), [http://fcon_1000.projects.nitrc.org/indi/cmi_healthy_brain_network/](http://fcon_1000.projects.nitrc.org/indi/cmi_healthy_brain_network/)
        
    - Australian Schizophrenia Research Bank: [http://www.schizophreniaresearch.org.au/bank/](http://www.schizophreniaresearch.org.au/bank/)
        
    - An online tool for searching publicly available datasets: [http://openneu.ro/metasearch/](http://openneu.ro/metasearch/)
        
    - A broader list of open datasets: [https://github.com/cMadan/openMorph](https://github.com/cMadan/openMorph)
        
    - Developmental datasets: see table 1 [here](https://pmc.ncbi.nlm.nih.gov/articles/PMC6842321/)
        
2. If you use exploratory data analysis, replicate the key finding in an independent sample, or use test-train cross-validation procedures as typically used in machine learning.
    
3. Get big samples.
    

There are many steps that should be taken to ensure that your science is **reproducible**. The problem can be summed up in the following quote:

_"An article about computational science in a scientific publication is not the scholarship itself, it is merely advertising of the scholarship. The actual scholarship is the complete software development environment and the complete set of instructions which generated the figures.” — David Donaho_

In general, you can use open code repositories such as GitHub ([https://github.com](https://github.com/)) to share your code and make sure the data are accessible. It is also possible to share data using servers such as Figshare ([https://figshare.com](https://figshare.com/)), but make sure you have ethics approval to do so first.

## More problems, some solutions

More details and some solutions to the problem are below:

- Great lay intro video to reproducibility problem: [https://www.youtube.com/watch?v=42QuXLucH3Q](https://www.youtube.com/watch?v=42QuXLucH3Q)
    



The replication crisis
* [http://www.bbc.com/news/science-environment-39054778](http://www.bbc.com/news/science-environment-39054778)
* [https://simplystatistics.org/posts/2016-08-24-replication-crisis/](https://simplystatistics.org/posts/2016-08-24-replication-crisis/)
* [Jaafar & Maweni, *F1000Research*, 2016, *A Failure to Reproduce: How Bad Biomedical Science Is Holding Us Back*](https://doi.org/10.12688/f1000research.8370.1)
* [Leek & Jager, *Annual Review of Statistics and Its Application*, 2017, *Is Most Published Research Really False?*](https://doi.org/10.1146/annurev-statistics-060116-054104)
* [Szucs & Ioannidis, *PLOS Biology*, 2017, *Empirical Assessment of Published Effect Sizes and Power in the Recent Cognitive Neuroscience and Psychology Literature*](https://doi.org/10.1371/journal.pbio.2000797)

* Study of biases in research: [Fanelli et al., *Proceedings of the National Academy of Sciences*, 2017, *Meta-Assessment of Bias in Science*](https://doi.org/10.1073/pnas.1618569114)
* [A reading list for the replication crisis](https://medium.com/@JohnBorghi/the-replication-crisis-reading-list-43d22a9e6a5a#.rkpblxm57)
* [Nice example of the problem in p-hacking: *The Garden of Forking Paths*](https://figshare.com/articles/The_Garden_of_Forking_Paths/2100379)
* [Challenges of reproducible science (*Science*, 2016)](http://science.sciencemag.org/content/354/6308/142?utm_campaign=toc_sci-mag_2016-10-06&et_rid=40163215&et_cid=868998)

The problem of insufficient power
* [https://garstats.wordpress.com/2017/02/04/small-sample-sizes/](https://garstats.wordpress.com/2017/02/04/small-sample-sizes/)
* [Button et al., *Nature Reviews Neuroscience*, 2013, *Power Failure: Why Small Sample Size Undermines the Reliability of Neuroscience*](https://doi.org/10.1038/nrn3475)
* [Vasishth et al., *Journal of Memory and Language*, 2018, *The Statistical Significance Filter Leads to Overoptimistic Expectations of Replicability*](https://doi.org/10.1016/j.jml.2018.07.004)
* [Dumas-Mallet et al., *Royal Society Open Science*, 2017, *Low Statistical Power in Biomedical Science: A Review of Three Human Research Domains*](https://doi.org/10.1098/rsos.160254)
* [Loken & Gelman, *Science*, 2017, *Measurement Error and the Replication Crisis*](https://doi.org/10.1126/science.aal3618)
* The power of small N designs: [Smith & Little, *Psychonomic Bulletin & Review*, 2018, *Small Is Beautiful: In Defense of the Small-N Design*](https://doi.org/10.3758/s13423-018-1451-8)

Problems with null hypothesis significance testing
* [Sometimes I'm Wrong blog](http://sometimesimwrong.typepad.com/wrong/2017/05/be-your-own-ahole.html)
* [Halsey et al., *Nature Methods*, 2015, *The Fickle P Value Generates Irreproducible Results*](https://doi.org/10.1038/nmeth.3288)
* [Mark et al., *JAMA Cardiology*, 2016, *Understanding the Role of P Values and Hypothesis Tests in Clinical Research*](https://doi.org/10.1001/jamacardio.2016.3312)
* [Colquhoun, *Royal Society Open Science*, 2014, *An Investigation of the False Discovery Rate and the Misinterpretation of p-Values*](https://doi.org/10.1098/rsos.140216)
* [Szucs & Ioannidis, *Frontiers in Human Neuroscience*, 2017, *When Null Hypothesis Significance Testing Is Unsuitable for Research: A Reassessment*](https://doi.org/10.3389/fnhum.2017.00390)


* On generalizability: [Yarkoni, *The Behavioral and Brain Sciences*, 2020, *The Generalizability Crisis*](https://doi.org/10.1017/S0140525X20001685)
* [Distorted incentives, from the Guardian](https://www.theguardian.com/science/2016/sep/21/cut-throat-academia-leads-to-natural-selection-of-bad-science-claims-study)
* A modelling study on the impact of distorted incentives: [Higginson & Munafò, *PLOS Biology*, 2016, *Current Incentives for Scientists Lead to Underpowered Studies with Erroneous Conclusions*](https://doi.org/10.1371/journal.pbio.2000995)
* [A course on how to call bullshit](http://callingbullshit.org/syllabus.html)
* [An overview on how things are changing](http://andrewgelman.com/2016/09/21/what-has-happened-down-here-is-the-winds-have-changed/)
* [A tongue-in-cheek syllabus with key references on problems with current science](https://thehardestscience.com/2016/08/11/everything-is-fucked-the-syllabus/)
* [Even replication studies are difficult: Bryan et al., *Proceedings of the National Academy of Sciences*, 2019, *Replicator Degrees of Freedom Allow Publication of Misleading Failures to Replicate*](https://doi.org/10.1073/pnas.1910951116)
* [Advantages of open science: McKiernan et al., *eLife*, 2016, *Point of View: How open science helps researchers succeed*](https://doi.org/10.7554/eLife.16800)
* [Nature editorial on code sharing](http://www.nature.com/news/why-scientists-must-share-their-research-code-1.20504?WT.mc_id=TWT_NatureNews)

Best practices for data sharing in neuroimaging
* [http://bids.neuroimaging.io](http://bids.neuroimaging.io)
* [Nichols et al., *Nature Neuroscience*, 2017, *Best Practices in Data Analysis and Sharing in Neuroimaging Using MRI*](https://doi.org/10.1038/nn.4500)
* [Gorgolewski & Poldrack, *PLOS Biology*, 2016, *A Practical Guide for Improving Transparency and Reproducibility in Neuroimaging Research*](https://doi.org/10.1371/journal.pbio.1002506)
* [Gorgolewski et al., *PLOS Computational Biology*, 2017, *BIDS Apps: Improving Ease of Use, Accessibility, and Reproducibility of Neuroimaging Data Analysis Methods*](https://doi.org/10.1371/journal.pcbi.1005209)

* [Tools and resources for open, reproducible science](https://osf.io/pu5vb)
* [Promoting reproducible science in imaging: Poldrack et al., *Nature Reviews Neuroscience*, 2017, *Scanning the Horizon*](https://doi.org/10.1038/nrn.2016.167)
* [A manifesto for reproducible science: Munafò et al., *Nature Human Behaviour*, 2017, *A Manifesto for Reproducible Science*](https://doi.org/10.1038/s41562-016-0021)
* [Resources for open science: Masuzzo & Martens, *Preprint*, 2017, *Do You Speak Open Science?*](https://doi.org/10.7287/peerj.preprints.2689v1)
* [Sharing code in neuroscience: Eglen et al., *Nature Neuroscience*, 2017, *Toward Standard Practices for Sharing Computer Code and Programs in Neuroscience*](https://doi.org/10.1038/nn.4550)
* [Strategies for improving reproducibility: Open Science Collaboration, *Psychological Science Under Scrutiny*, 2017, *Maximizing the Reproducibility of Your Research*](https://doi.org/10.1002/9781119095910.ch1)
* [Overview of the problem: Forstmeier et al., *Biological Reviews*, 2017, *Detecting and Avoiding Likely False-positive Findings*](https://doi.org/10.1111/brv.12315)
* [An open book on practices for reproducible science](https://www.practicereproducibleresearch.org)
* [Good enough practice for scientific computing: Wilson et al., *PLOS Computational Biology*, 2017, *Good Enough Practices in Scientific Computing*](https://doi.org/10.1371/journal.pcbi.1005510)
* [A signable pledge for open science lays out some core ingredients](http://www.researchtransparency.org)
* [Guidelines for optimal research conduct](https://pigee.wordpress.com/2016/12/31/a-commitment-to-better-research-practices-brps-in-psychological-science/)
* [Some resources on reproducible research, by David Donoho](http://reproducibleresearch.net)
* [Software for checking statistical results in your manuscript](http://statcheck.io/about.php)
* [A course on reproducible neuroimaging from the Poldrack Lab](http://www.reproducibleimaging.org/module-intro/05-the-modules/)
* [Another course on reproducible imaging from the brain hack crew](https://www.onlinebrainintensive.com)
* [An article on preregistration: Nosek et al., *PNAS*, 2018, *The Preregistration Revolution*](https://doi.org/10.1073/pnas.1708274114)
* [The career costs and benefits of reproducible science: Poldrack, *Neuron*, 2019, *The Costs of Reproducibility*](https://doi.org/10.1016/j.neuron.2018.11.030)
* [An overview of registered reports](https://www.nature.com/articles/d41586-019-02674-6)
* [A defence of NHST: Mayo, *European Journal of Clinical Investigation*, 2019, *P-value Thresholds: Forfeit at Your Peril*](https://doi.org/10.1111/eci.13170)
* [On measurement noise and reproducibility: Loken & Gelman, *Science*, 2017, *Measurement Error and the Replication Crisis*](https://doi.org/10.1126/science.aal3618)
* [On small effects in psychology: Götz et al., *Perspectives on Psychological Science*, 2022, *Small Effects*](https://doi.org/10.1177/1745691620984483)
* [Accounting for errors in daily workflows: Strand, *Psychological Methods*, 2025, *Error Tight*](https://doi.org/10.1037/met0000547)
* [Inzlicht et al., *SSRN Electronic Journal*, 2015, *News of Ego Depletion's Demise Is Premature*](https://doi.org/10.2139/ssrn.2659409)
* [Why most published research findings are false: Ioannidis, *PLoS Medicine*, 2005](https://doi.org/10.1371/journal.pmed.0020124)




