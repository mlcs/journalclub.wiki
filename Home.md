In this Wiki we summarize all important information in the group including paper summaries, videos, etc.
Feel free to add or change the content.

## Table of Contents

[Overview of Papers](#papers)



***


    
<a name="papers"/>

# Overview of Papers
[Renard 2019](#Renard2019)

[Petersik 2020](#Petersik2020)  

***


<a name="Petersik2020"/>

## Petersik 2020: Probabilistic forecasting of El Nino using NN Models 
====================================================================

ENSO forecasting using Gaussian density neural networks (GDNN) and Quantile Regression Neural Networks (QRNN).
-   GDNNs outperform QRNN because prior assumptions on distribution compensate for small dataset
-   high prediction skill by using few variables (ONI, WWV, DMI, zonal wind stress anomaly, metric of ECNS)

Model:
-   GDNN: ensemble of multilayer perceptrons with mean and variance output nodes
-   QRNN: predicts the location of a quantile
-   Regularization by dropout and early stopping
-   output of the models are the ONI for lead time

Predictor Variables:
-   Oceanic Nino Index (ONI): 3 month running average of SST anomaly in NINO 3.4 region
-   WWV: volume of water at 20\(^\circ\)C isotherm
-   Dipole Mode Indes (DMI): difference between the monthly area-averaged SSTA of the western and southeastern equatorial Indian Ocean
-   zonal wind stress anomaly in the western Pacific
-   ECN

Results:
-   Anomaly correlation coefficient (ACC): Pearson correlation between predicted mean and observed ONI
-   Quantile skill score (QSS): positive QSS indicates that the model is better than the reference
-   For El Nino time periods ACC have weak seasonal variation in contrast to La Nina
-   GDNN outperforms QRNN in ACC and QSS

Questions and Critics:
-   importance of parameters for the prediction (heat map)
-   evaluation of input variables, e.g. start with 20 adhoc predictors and reduce them by tracking prediction quality
-   weak discussion of uncertainties
-   correlation ACC do not predict absolute values of ONI
-   humming distance: normalized missing links in network
-   La nina is usually better predicted than El nino, which is in contrast to Fig. 2


<a name="Renard2019"/>

## Renard 2019: Hidden Climate Indices from Occurances of Hydrologic Extremes 

Develop a probabilistic model with a set of latent variables which is used to describe temporal and spatial extreme precipitation. The learned latent variables are called hidden climate indices (HCIs) which show correlation to climate variables in some cases.
-   avoid relying on standard climate indices, which might be poor predictors
-   showing method on synthetic case, Australian coast line (ENSO dependent) and floods in France

Method:
-   Occurances of event are described by Bernoulli distribution
-   spatial parameters are multivariate Gaussian distributions
-   conditional independence between parameters in space and time
-   stepwise Bayesian inference using adaptive MCMC
-   similar method that probabilistic PCA

Case studies and results:
-   Synthetic data are well described by model even with missing data, standard effect of hidden variables show significance
-   Eastern Australian spring floods are described by K=3 HCIs, where the first HCI correlates with the NINO4 index
-   Autumn floods in France are also well described by the model with K=6 HCIs. The HCIs do not correlated to standard climate indices. The first index slightly correlates with large convection in the north of France and strong winds in the south of France.

Improvements:
-   include interactions between parameters of HCIs
-   go beyond linear time or space behaviour

Discussion:
-   comparison to correlation network for teleconnections
-   how many parameters to choose
-   PDO and NAO are indices which result of PCA
-   Oni is a three month average of Nino3.4, adapted ONI with thirty year average of temperature
-   main message: creating time series from discrete occurance extreme events
-   extreme value distributions: maximum of each block in a time series (used in hydrology for the worst floods)


