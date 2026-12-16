# Variance-options-in-rough-volatility-models
Codes used for the numerical evaluations

This repository gives details of the numerical testing for the paper [Large deviations for integrated exponentials of Gaussian Volterra processes - application to variance options](https://arxiv.org/abs/2611.34567) with Antoine Jacquier, Mugad Oumgari and Lingjiong Zhu.

The paper considers stochastic volatility models of the form $dS_t = S_t \sigma(Y_t) dB_t$ where $Y_t$ is a rough volatility process. Two choices are considered for $Y_t$:

* $Y_t = y_0 + W_t^H$ where $W_t^H$ is a fractional Brownian motion with Hurst index $H$

* $Y_t = \int_0^t K_H(s,t) dW_s$ where $K_H(s,t) = \sqrt{2H}(t-s)^{H-1/2}$ is the Riemann-Liouville kernel

The $N$-component mixed rough Bergomi model is obtained by taking $$\sigma^2(y) = v_0 \sum_{i=1}^N w_i e^{\eta_i y}$$ where the weights are normalized as $\sum_{i=1}^N w_i=1$.

Section 3 presents short maturity predictions for the implied volatility of options on realized variance in a model driven by a RL stochastic process. The short maturity asymptotics of the option prices is expressed in terms of a rate function $J(K)$ which is given by the solution of a variational problem. This variational problem can be solved analytically in an expansion in log-moneyness $y=\log(K/K_{ATM})$, giving an expansion for the rate function of the form $J_V(K) = j_2 y^2 + j_3 y^3 + O(y^4)$. This expansion can be translated into a prediction for the implied volatility of variance options

$$\sigma_{BS}(K,T) = \sigma_{ATM}(T) + s(T) y + O(y^2)$$

Proposition 4.1 gives the short maturity asymptotics $T\to 0$ for the ATM vol and skew $\sigma_{ATM}(T),s(T)$ in analytical form.

Section 4.3 presents a test for these predictions by comparing with a direct numerical solution of the variational problem. 


## Additional testing

*Additional tests.* A linear model for the implied volatility which is consistent with Proposition 4.1 has the form

$$\sigma_{BS}^{\rm lin}(K,T) = T^{H-1/2} (a(H) + b(H) y)$$.  (1)

where the coefficients $a(H),b(H)$ are calculable. We compared the predictions from this model with the Monte Carlo simulation of Lacombe, Muguruza, Stone (2021), [Asymptotics of volatility derivatives in multi-factor rough volatility models](https://arxiv.org/abs/1903.02833). In Figure 2 of their paper they present a similar comparison. The plots below compare the MC results from their Figure 2 against the results from (1).







