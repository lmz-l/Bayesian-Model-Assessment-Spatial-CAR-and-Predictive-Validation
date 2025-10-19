# Bayesian-Model-Assessment-Spatial-CAR-and-Predictive-Validation


Project Overview
This project implements Bayesian hierarchical models with posterior predictive checks to assess model fit for spatial and non-spatial data. The work demonstrates advanced Bayesian methodology including conditional autoregressive (CAR) priors, Gibbs sampling derivations, and comprehensive model validation techniques.

Problem 1: Spatial CAR Model
​1a: Derived likelihood function for hierarchical model

​1b: Analyzed conditional independence properties

​1c: Derived inverse gamma posterior for variance parameter

​1d: Full conditional distributions for spatial random effects using CAR prior

Problem 2: Multivariate Normal Sampling
Implemented efficient sampling from multivariate normal distribution using Cholesky decomposition

Derived transformation method for precision matrix sampling

Problem 3: Exponential Model with Posterior Predictive Checks
Bayesian analysis of waiting time data with conjugate Gamma prior

Generated posterior predictive distributions

Computed Bayesian p-values for multiple test statistics (min, quantiles, median, SD)

Identified poor model fit through extreme p-values

Problem 4: Log-Normal Model Comparison
Transformed data to normality and applied normal-inverse gamma prior

Conducted comprehensive posterior predictive checks

Demonstrated superior model fit compared to exponential model
