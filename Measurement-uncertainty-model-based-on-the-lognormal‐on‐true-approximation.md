# Measurement uncertainty model based on the lognormal-on-true approximation

## Abstract

This document describes a simplified model for representing measurement uncertainty in occupational exposure assessment. The model assumes a lognormal distribution of relative error centered on the unknown true value and derives the resulting bias in simulated true values when conditioning on an observed measurement. While the formulation does not rigorously respect the direction of uncertainty propagation, it provides a transparent approximation useful for Monte Carlo simulations under regulatory uncertainty constraints.

---

### 1. Definitions

Let\
  $`\quad\begin{align}
    i \in \{1, …, n\}  &\text{index for measurements}       \\
    j \in \{1, …, M\}  &\text{index for Monte Carlo trials} 
  \end{align}`$

Random variables\
  $`\quad\begin{align}
    TWA_{obs,i}  &\text{random variable representing possible observations of the true value}  \\
    E_i          &\text{lognormally distributed random variable representing the relative error}
  \end{align}`$

Realisations\
  $`\quad\begin{align}
    twa_{obs,i}           &\text{a realisation of }TWA_{obs,i}                         \\
    twa_{true,i}          &\text{the unknown true value for measurement }i             \\  
    \varepsilon_{i,j}     &\text{a realisation of }E_i \text{ in trial }j              \\  
    twa_{true,i,j}        &\text{simulated true value in trial }j \text{ for measurement }i
  \end{align}`$

Model parameter\
  $`\quad\begin{align}
    CV_{t,i} &\text{  coefficient of variation representing relative uncertainty}            
  \end{align}`$\
  $`\quad\; CV_{t,i} = \dfrac{\text{total standard uncertainty on measurement } i}{twa_{obs,i}} \qquad\qquad\qquad (1) `$

***
***
***
# Measurement uncertainty model based on the lognormal-on-true approximation

## Abstract

This document describes a simplified model for representing measurement uncertainty in occupational exposure assessment. The model assumes a lognormal distribution of relative error centered on the unknown true value and derives the resulting bias in simulated true values when conditioning on an observed measurement. While the formulation does not rigorously respect the direction of uncertainty propagation, it provides a transparent approximation useful for Monte Carlo simulations under regulatory uncertainty constraints.

---

### 1. Definitions

Let  
$`\quad\begin{align}
i \in \{1, \dots, n\} \quad & \text{index for measurements} \qquad (1) \\
j \in \{1, \dots, M\} \quad & \text{index for Monte Carlo trials}
\end{align}`$

Random variables  
$`\quad\begin{align}
TWA_{\text{obs},i} \quad & \text{random variable representing possible observations of the true value} \\
E_i \quad                & \text{lognormally distributed random variable representing the relative error}
\end{align}`$

Realisations  
$`\quad\begin{align}
twa_{\text{obs},i} \quad        & \text{a realisation of } TWA_{\text{obs},i} \\
twa_{\text{true},i} \quad       & \text{the unknown true value for measurement } i \\
\varepsilon_{i,j} \quad         & \text{a realisation of } E_i \text{ in trial } j \\
twa_{\text{true},i,j} \quad     & \text{simulated true value in trial } j \text{ for measurement } i
\end{align}`$

Model parameter  
$`\quad CV_{t,i} = \frac{\text{total standard uncertainty on measurement } i}{twa_{\text{obs},i}} \qquad (2)`$

---

Let me know if you’d like me to continue formatting the next sections (`2. Lognormal-on-true model`, `3. Expected bias`, etc.) in the same style.

***
***
***
















































**Model parameter**  
  *CV*<sub>t,i</sub>  coefficient of variation representing relative uncertainty:

  $CV_{t,i} = \dfrac{\text{total standard uncertainty on measurement } i}{twa_{obs,i}} \qquad (1)$

---

## 2. Lognormal-on-true model

The idealised form of the uncertainty model is:

  $TWA_{obs,i} = twa_{true,i} \cdot E_i \qquad (2)$

with:

  $E_i \sim \text{Lognormal}(\mu_i, \sigma_i^2) \qquad (3)$

Parameters of the distribution:

  $\sigma_i = \sqrt{\ln(1 + CV_{t,i}^2)} \qquad (4)$  
  $\mu_i = -\dfrac{1}{2} \ln(1 + CV_{t,i}^^2) \qquad (5)$

The observation is a realisation of the random variable:

  $twa_{obs,i} \in TWA_{obs,i} \qquad (6)$

Substituting gives:

  $twa_{obs,i} \in twa_{true,i} \cdot E_i \qquad (7)$  
  $twa_{obs,i} = twa_{true,i} \cdot \varepsilon_{i,j} \qquad (8)$  
  $\varepsilon_{i,j} \in E_i \sim \text{Lognormal}(\mu_i, \sigma_i^2) \qquad (9)$

Solving for the true value:

  $twa_{true,i,j} = \dfrac{twa_{obs,i}}{\varepsilon_{i,j}} \qquad (10)$

While this model uses lognormal uncertainty correctly, it implicitly centers the simulated true values on the observation *twa*<sub>obs,i</sub>, rather than the unknown true value.

---

## 3. Expected bias

The expected value of the random variable *TWA*<sub>true,i</sub> is:

  $\mathbb{E}\left[ TWA_{true,i} \right] = twa_{obs,i} \cdot \mathbb{E}\left[ \dfrac{1}{E_i} \right] \qquad (11)$

Let:

  $Y = \ln(E_i) \sim \mathcal{N}(\mu_i, \sigma_i^2) \qquad (12)$

Then:

  $\mathbb{E}\left[ \dfrac{1}{E_i} \right] = \mathbb{E}\left[ e^{-Y} \right] = e^{-\mu_i + \frac{1}{2} \sigma_i^2} \qquad (13)$

Substituting $\mu_i = -\dfrac{1}{2} \sigma_i^2$:

  $\mathbb{E}\left[ \dfrac{1}{E_i} \right] = e^{\sigma_i^2} \qquad (14)$

Therefore:

  $\mathbb{E}\left[ TWA_{true,i} \right] = twa_{obs,i} \cdot e^{\sigma_i^2} \qquad (15)$

This results in a relative bias:

  $\text{Bias factor} = \dfrac{\mathbb{E}[TWA_{true,i}]}{twa_{true,i}} \approx e^{\sigma_i^2} \qquad (16)$

> The approximation assumes $twa_{obs,i} \approx twa_{true,i}$, which is reasonable when $CV_{t,i}$ is small.

Typical values:

| CVt  | Approx. Bias Factor |
|------|---------------------|
| 0.10 | 1.010 (+1.0%)       |
| 0.15 | 1.023 (+2.3%)       |
| 0.20 | 1.040 (+4.0%)       |
| 0.25 | 1.063 (+6.3%)       |

---

## 4. Practical stance

Despite its conceptual limitations, the lognormal-on-true model is retained because:

- It respects positivity (no negative values)  
- It reflects the lognormal nature of measurement error  
- It yields plausible results within the regulatory range of uncertainty

Until a more formally correct approach is implemented (e.g. Bayesian inference), this approximation is considered a transparent and acceptable solution.

***

***
