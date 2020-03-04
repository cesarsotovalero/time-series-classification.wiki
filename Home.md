**timeSeriesClassification** is a package for facilitating time series classification tasks in Weka. 

This package implements the following functionalities: 

- **DTWDistance**: a distance function based on the dynamic time warping dissimilarity measure, [DTW](https://en.wikipedia.org/wiki/Dynamic_time_warping) 
- **DTWSearch**: the nearest neighbors algorithm for the classification of time series, which takes advantage of the [Keogh’s lower bound technique](https://www.cs.ucr.edu/~eamonn/LB_Keogh.htm) in order to reduce the computational cost of the classification with DTW
- **NumerosityReduction**: a filter for numerosity reduction of time series, which is an implementation of the "[Fast time series classification using numerosity reduction](https://dl.acm.org/doi/10.1145/1143844.1143974)" algorithm for Weka.

