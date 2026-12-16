# Variance-options-in-rough-volatility-models
Codes used for the numerical evaluations

This repository gives details of the numerical testing for the paper [Large deviations for integrated exponentials of Gaussian Volterra processes - application to variance options](https://arxiv.org/abs/2611.34567) with Antoine Jacquier, Mugad Oumgari and Lingjiong Zhu.

The paper considers stochastic volatility models of the form $dS_t = S_t \sigma(Y_t) dB_t$ where $Y_t$ is a rough volatility process. Two choices are considered for $Y_t$:

* $Y_t = y_0 + W_t^H$ where $W_t^H$ is a fractional Brownian motion with Hurst index $H$

* $Y_t = \int_0^t K_H(s,t) dW_s$ where $K_H(s,t) = \sqrt{2H}(t-s)^{H-1/2}$ is the Riemann-Liouville kernel

  
