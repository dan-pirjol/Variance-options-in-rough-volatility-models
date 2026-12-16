# Variance-options-in-rough-volatility-models


This repository gives details of the numerical testing for the paper [Large deviations for integrated exponentials of Gaussian Volterra processes - application to variance options](https://arxiv.org/abs/2611.34567) with Antoine Jacquier, Mugad Oumgari and Lingjiong Zhu.

The paper considers stochastic volatility models of the form $dS_t = S_t \sigma(Y_t) dB_t$ where $Y_t$ is a rough volatility process. Two choices are considered for $Y_t$:

* $Y_t = y_0 + W_t^H$ where $W_t^H$ is a fractional Brownian motion with Hurst index $H$

* $Y_t = \int_0^t K_H(s,t) dW_s$ where $K_H(s,t) = \sqrt{2H}(t-s)^{H-1/2}$ is the Riemann-Liouville kernel

The $N$-component mixed rough Bergomi model is obtained by taking $$\sigma^2(y) = v_0 \sum_{i=1}^N w_i e^{\eta_i y}$$ where the weights are normalized as $\sum_{i=1}^N w_i=1$.

Section 4 presents short maturity predictions for the implied volatility of options on realized variance in a model driven by a RL stochastic process. The short maturity asymptotics of the option prices is expressed in terms of a rate function $J(K)$ which is given by the solution of a variational problem. This variational problem can be solved analytically in an expansion in log-moneyness $y=\log(K/K_{ATM})$, giving an expansion for the rate function of the form $J_V(K) = j_2 y^2 + j_3 y^3 + O(y^4)$. This expansion can be translated into a prediction for the implied volatility of variance options

$$\sigma_{BS}(K,T) = \sigma_{ATM}(T) + s(T) y + O(y^2)$$

Proposition 4.1 gives the short maturity asymptotics $T\to 0$ for the ATM vol and skew $\sigma_{ATM}(T),s(T)$ in analytical form. The results reproduce and simplify the predictions of [Alos, Garcia-Lorite and Muguruza (2018)](https://arxiv.org/abs/1808.03610).

Section 4.3 presents a test for these predictions by comparing with a direct numerical solution of the variational problem by discretization with n=5,10,20,40 points. 
The Mathematica code used to produce Figure 1 in the paper is attached (*RateFunctionNumericalOptimization.nb*)


## Additional testing

*Monte Carlo tests.* A linear model for the implied volatility which is consistent with Proposition 4.1 has the form

$$\sigma_{BS}^{\rm lin}(K,T) = T^{H-1/2} (a(H) + b(H) y)$$.        (1)

where the coefficients $a(H),b(H)$ are calculable. 

Here we compare the predictions from this model with the Monte Carlo simulation of Lacombe, Muguruza, Stone (2021), [Asymptotics of volatility derivatives in multi-factor rough volatility models](https://arxiv.org/abs/1903.02833) on the case of the 1-component rough Bergomi model with $\eta=2$. They present a similar comparison in Figure 2 of their paper. 

The plots below compare the MC results from their Figure 2 against the results from (1). For added clarity, only several maturities are shown. The dots were extracted from Figure 2 of their paper with Claude. 

**Case 1: $H<1/2$**. The maturity dependence is given by the $T^{H-1/2}$ factor in (1).

<img width="645" height="488" alt="figure1" src="https://github.com/user-attachments/assets/e861cd80-9987-4d70-b834-b1215ef0ac5c" />

**Case 2: $H=1/2$**. For the Markovian case the maturity dependence cancels out at leading order. For this case, the asymptotic implied volatility is known exactly from that for Asian options in the Black-Scholes model and the higher order terms in log-moneyness are known to all orders. Keeping 4 terms in the expansion is sufficiently accurate.

$$ \sigma_{BS}(K,0) = \frac{\eta}{\sqrt3} \Big( 1 + \frac{1}{10} y - \frac{23}{2100} y^2 + \frac{1}{3500} y^3 + O(y^4) \Big)$$

Maturity dependence is introduced only at subleading order in $T$, which corresponds to the higher order terms in the expansion $\sigma_{BS}(K,T) = \sigma_{BS}^{(0)}(K) + \sigma_{BS}^{(1)}(K) T + O(T^2)$. The $O(T)$ term is known from [Subleading corrections to the Asian implied volatility in the Black-Scholes model](https://arxiv.org/abs/2407.05142).  The comparison with the MC simulation is shown below.

<img width="604" height="408" alt="figure2" src="https://github.com/user-attachments/assets/65d4ab4b-3424-4a32-8ae5-0e9e60842c83" />

The note attached gives more details of the tests.







