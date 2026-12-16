# Variance-options-in-rough-volatility-models
Codes used for the numerical evaluations

This repository gives details of the numerical testing for the paper [Large deviations for integrated exponentials of Gaussian Volterra processes - application to variance options](https://arxiv.org/abs/2611.34567) with Antoine Jacquier, Mugad Oumgari and Lingjiong Zhu.

The paper considers stochastic volatility models of the form $dS_t = S_t \sigma(Y_t) dB_t$ where $Y_t$ is a rough volatility process. Two choices are considered for $Y_t$:

* $Y_t = y_0 + W_t^H$ where $W_t^H$ is a fractional Brownian motion with Hurst index $H$

* $Y_t = \int_0^t K_H(s,t) dW_s$ where $K_H(s,t) = \sqrt{2H}(t-s)^{H-1/2}$ is the Riemann-Liouville kernel

The $N$-component rough Bergomi model is obtained by assuming that the stochastic volatility is a mixture of exponentials $$\sigma(y) = \sum_{i=1}^N w_i e^{\eta_i y}$$

Section 3 presents short maturity predictions for the implied volatility of options on realized variance in a model driven by a RL stochastic process. Expanding to linear order in log-moneyness $y=\log(K/K_{ATM})$, the implied volatility is expressed through the ATM and skew as $$\sigma_{BS}(K,T) = \sigma_{ATM}(T) + s(T) y + O(y^2)$$

