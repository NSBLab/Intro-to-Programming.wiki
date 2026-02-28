One way of looking at the brain is to treat it as a continuous physical object, rather than a collection of discrete, functionally specialized areas. This approach is formally captured by neural field theory (NFT), which models brain activity as continuous spatial fields, rather than signals exchanging between discrete locations in the brain. A natural consequence of this view is that the eigenmodes of the geometry of the brain represent fundamental resonant modes, and that any spatial pattern in the brain (e.g., of activation, gene expression, etc), can be explained using a weighted sum of these modes. This note outlines some key materials for learning more about this area.

Where should I start? 
This [paper](https://pubmed.ncbi.nlm.nih.gov/27157788/) sets the rationale for why eigenmodes of cortical geometry are informative of function, and this [paper](https://www.sciencedirect.com/science/article/abs/pii/S0010448505001867) outlines a practical way of extracting the eigenmodes from imaging data.

What are eigenmodes?
There are a lot of resources in the maths page of this wiki for learning about what eigenmodes are and how they are derived, as well as the calculus involved in NFT and associated models.

Here is a nice introduction to how eigenvectors and eigenvalues are useful for neuroscience: https://osf.io/evqhy/

NFT focuses in particular on obtaining eigenmodes of the [Laplace-Beltrami Operator](https://en.wikipedia.org/wiki/Laplace%E2%80%93Beltrami_operator). In the lab, we have  been using methods and software developed by Martin Reuter. We use [LaPy software](https://github.com/Deep-MI/LaPy). Further resources can be found at his [website](http://reuter.mit.edu/). Someone else who has worked extensively on this problem is [Moo K Chung](https://pages.stat.wisc.edu/~mchung/).

Our own Python package [neuromodes](https://github.com/NSBLab/neuromodes) provides a unified framework and several tutorials for computing geometric eigenmodes of brain structures and using them to map and model structure and function.

What is neural field theory?
Some general articles about brain modelling (including NFT):
https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1000092 
https://www.nature.com/articles/nn.4497 

This paper outlines reason why one might prefer NFT over discrete approaches to modelling the brain:
https://pubmed.ncbi.nlm.nih.gov/30780309/

This is a general review of NFT and its history:
https://mna.episciences.org/9228

And this paper explains why eigenmodes of the cortical surface are informative of brain function, according to NFT: 
https://pubmed.ncbi.nlm.nih.gov/27157788/

In addition to James' article:
https://pubmed.ncbi.nlm.nih.gov/37258669/

Software for running various NFT models and associated paper:
https://github.com/BrainDynamicsUSYD/nftsim 
https://journals.plos.org/ploscompbiol/article/file?id=10.1371/journal.pcbi.1006387&type=printable

Other reading
Geometric eigenmodes are compared to connectome eigenmodes in terms of how well they can account for function. Connectome eigenmodes are derived as eigenvectors of the Graph Laplacian, and discrete generalization of the Laplacian operator. Here is a nice tutorial explainig the Graph Laplacian and diffusion processes on graphs:
https://simonensemble.github.io/pluto_nbs/graph_diffusion_blog.jl.html