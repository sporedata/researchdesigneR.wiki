## 1. Use cases: in which situations should I use this method?
1. Whenever a collection of questions (items) is believed to represent a latent variable (also called factor or dimension). Examples include quality of life, depression, anxiety, physical function etc.

<!-- ### Potential applications to patient-centered research (use cases); @todo high impact publications -->

## 2. Input: what kind of data does the method require?
Multiple variables representing questions that are believed to relate to latent variables
<!-- ## Pre-requisites -->

## 3. Algorithm: how does the method work?

### Model mechanics <!-- motion graphics when available; @todo math using alcock and harvard4 principles -->
Factor analysis is a method to describe how variables vary together (for example their correlation). The shared variability is hypothesized to represent a common latent variable.
Factor analysis is usually classified as;
   * Exploratory factor analysis: when there is no prespecified hypothesis of the latent variable structure.
   * Confirmatory factor analysis: whenever there is a hypothesis regarding the underline structure of the latent variable.
   * Bifactor modeling: whenever the factor structure could be explained by one overall structure (also known as g + other factors connecting to each of the items)
   * Multilevel confirmatory factor analysis: where any given item can be connected to more than one factor.
### Reporting guidelines

### Data science packages 

* [mirt: Multidimensional Item Response Theory](https://cran.r-project.org/web/packages/mirt/index.html)
* [mirtCAT: Computerized Adaptive Testing with Multidimensional Item Response Theory](https://cran.r-project.org/web/packages/mirtCAT/index.html)

### Suggested companion methods
* [Inferential test](https://github.com/sporedata/researchdesigneR/wiki/01.Association02.Inferential-tests)
* [Single group method](https://github.com/sporedata/researchdesigneR/wiki/01.Association04.Models-with-grouped-outcomes)
* [Correlation](https://github.com/sporedata/researchdesigneR/wiki/01.Association02.Inferential-tests)
* [Structural equation modelling]()
### Learning materials
1. Books
* [Latent variable modeling using R](https://www.amazon.com/Latent-Variable-Modeling-Using-R/dp/1848726996)    
* [Latent variable modeling with R](https://www.amazon.com/Latent-Variable-Modeling-Holmes-Finch/dp/0415832454)
2. Articles
   * [Common references for latent variable](https://github.com/sporedata/researchdesigneR/wiki/08.Latent-variable-modeling.Common-references-for-latent-variable-modeling)

## 4. Output: how do I interpret this method's results? 
### Mock conclusions or most frequent format for conclusions reached at the end of a typical analysis.
### Tables, plots, and their interpretation
![Table to display factor analysis results with different factor solutions]([Imgur](https://i.imgur.com/FPTyV5g.png))[[1]](#1)

## 5. SporeData-specific
### Templates
* [List of psychometric properties commonly used scales](https://docs.google.com/spreadsheets/d/1qrVI4xvk3sNa4inZ1HzQLwk3t9-BJTWhzoUqGikuveQ/edit#gid=0)
 
### Data science functions

## References
<a id="1">[1]</a> [Knekta E, Runyon C, Eddy S. One size doesn’t fit all: Using factor analysis to gather validity evidence when using surveys in your research.](https://www.lifescied.org/doi/full/10.1187/cbe.18-04-0064) CBE—Life Sciences Education. 2019;18(1):rm1.
