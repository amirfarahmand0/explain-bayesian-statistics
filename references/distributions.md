# Distributions: introduction cards and conjugate pairs

Use a card the first time a distribution appears in a conversation: its story, where it lives, mean and variance, and why it is showing up. Give the density only when it will be used, and then drop the constant if the goal is to recognise a posterior.

Parameterisations used here: normal by mean and **variance**; gamma by shape $\alpha$ and **rate** $\beta$ (mean $\alpha/\beta$); exponential by rate. Say which one you are using; software often differs (Stan and R use the standard deviation for the normal).

## Contents

1. Cards for the common distributions
2. Conjugate pairs with their pseudo-data readings
3. Mixture relationships (how the long-tailed ones arise)
4. Kernels to recognise at sight
5. Useful identities
6. How to draw from each (simulation recipes)

---

## 1. Cards

### Binomial, $y\sim\mathrm{Bin}(n,\theta)$
- **Story.** Number of successes in $n$ exchangeable yes/no trials, each with success probability $\theta$.
- **Lives on.** $0,1,\dots,n$.
- **Mean, variance.** $n\theta$, $n\theta(1-\theta)$.
- **Kernel in $\theta$.** $\theta^y(1-\theta)^{n-y}$.

### Beta, $\theta\sim\mathrm{Beta}(\alpha,\beta)$
- **Story.** A distribution for a probability or proportion.
- **Lives on.** $(0,1)$. Beta$(1,1)$ is flat.
- **Mean, variance.** $\dfrac{\alpha}{\alpha+\beta}$, $\dfrac{\alpha\beta}{(\alpha+\beta)^2(\alpha+\beta+1)}$. Mode $\dfrac{\alpha-1}{\alpha+\beta-2}$.
- **Density.** $\propto\theta^{\alpha-1}(1-\theta)^{\beta-1}$.
- **Why here.** Same shape in $\theta$ as the binomial likelihood. Read as $\alpha-1$ earlier successes and $\beta-1$ earlier failures; $\alpha+\beta$ plays the part of a prior sample size.

### Normal, $y\sim\mathrm N(\mu,\sigma^2)$
- **Story.** A sum or average of many small independent influences (central limit theorem); measurement error.
- **Lives on.** The whole line.
- **Density.** $\propto\exp\!\big(-\frac{(y-\mu)^2}{2\sigma^2}\big)$.
- **Good to know.** Sums of independent normals are normal. A normal whose mean is itself normal is normal: if $y\mid\theta\sim\mathrm N(\theta,\sigma^2)$ and $\theta\sim\mathrm N(\mu,\tau^2)$ then $y\sim\mathrm N(\mu,\sigma^2+\tau^2)$. This one fact does most of the work in hierarchical normal models.
- **Precision.** $1/\sigma^2$. Many results are simplest in precisions.

### Lognormal
- **Story.** A product of many positive factors; a positive quantity whose logarithm is normal.
- **Good to know.** $e^{\mu}$ is the median (geometric mean) and $e^{\sigma}$ the geometric standard deviation; the mean is $e^{\mu+\sigma^2/2}$.

### Poisson, $y\sim\mathrm{Poisson}(\theta)$
- **Story.** Count of events that occur independently at a steady rate. With exposure $x$ (time, population): $\mathrm{Poisson}(x\theta)$.
- **Lives on.** $0,1,2,\dots$
- **Mean, variance.** Both $\theta$. That equality is the assumption real counts often break (overdispersion).
- **Kernel in $\theta$.** $\theta^{y}e^{-\theta}$; for $n$ counts $\theta^{\sum y_i}e^{-n\theta}$.

### Exponential, $y\sim\mathrm{Expon}(\theta)$
- **Story.** Waiting time until the next event when events come at rate $\theta$. Memoryless: having waited does not change what is left.
- **Mean, variance.** $1/\theta$, $1/\theta^2$. It is Gamma$(1,\theta)$.

### Gamma, $\theta\sim\mathrm{Gamma}(\alpha,\beta)$
- **Story.** A distribution for a positive quantity, especially a rate. Sum of $\alpha$ exponential waiting times when $\alpha$ is a whole number.
- **Mean, variance.** $\alpha/\beta$, $\alpha/\beta^2$. Mode $(\alpha-1)/\beta$ for $\alpha\ge1$.
- **Density.** $\propto\theta^{\alpha-1}e^{-\beta\theta}$.
- **Why here.** Conjugate for the Poisson and exponential rate and for a normal precision. Read as $\alpha-1$ earlier events in $\beta$ units of exposure.

### Inverse-gamma and scaled inverse-chi-square
- **Story.** Distributions for a variance. If a precision is gamma, the variance is inverse-gamma.
- **Scaled form.** $\sigma^2\sim\text{Inv-}\chi^2(\nu,s^2)$ is the distribution of $\nu s^2/X$ with $X\sim\chi^2_\nu$; it equals Inv-gamma$(\nu/2,\ \nu s^2/2)$. Mean $\frac{\nu}{\nu-2}s^2$ for $\nu>2$.
- **Read as.** Information worth $\nu$ observations with average squared deviation $s^2$.
- **To draw.** Draw $X\sim\chi^2_\nu$, return $\nu s^2/X$.

### Chi-square, $\chi^2_\nu$
- **Story.** Sum of $\nu$ squared standard normals. It is Gamma$(\nu/2,\ 1/2)$.

### Student $t$, $t_\nu(\mu,\sigma^2)$
- **Story.** A normal whose variance is uncertain. Bell-shaped with heavier tails; tolerates outliers.
- **Parameters.** Centre $\mu$, scale $\sigma$, degrees of freedom $\nu$. $\nu=1$ is the Cauchy (no mean); $\nu\to\infty$ is the normal.
- **Mean, variance.** $\mu$ for $\nu>1$; $\frac{\nu}{\nu-2}\sigma^2$ for $\nu>2$.
- **Why here.** The marginal posterior of a normal mean when the variance is unknown; a robust replacement for the normal; a weakly informative prior.

### Half-Cauchy, half-$t$, half-normal
- **Story.** The positive half of a symmetric distribution centred at zero; used as priors for a standard deviation. The half-Cauchy has a broad peak at zero and a slowly falling tail, so it allows small values and does not forbid large ones.

### Negative binomial
- **Story.** A count that is Poisson with a rate that itself varies according to a gamma. Counts with more spread than a Poisson.
- **Mean, variance** (from $\theta\sim\mathrm{Gamma}(\alpha,\beta)$, $y\mid\theta\sim\mathrm{Poisson}(\theta)$): $\alpha/\beta$ and $\frac{\alpha}{\beta^2}(\beta+1)$.
- **Why here.** The predictive distribution in the Poisson and gamma model.

### Beta-binomial
- **Story.** A binomial count whose success probability varies according to a beta. The predictive distribution for the number of successes in future trials under a beta posterior.
- **Spread.** For $m$ trials, mean $m\mu$ with $\mu=\alpha/(\alpha+\beta)$, and variance $m\mu(1-\mu)\times\dfrac{\alpha+\beta+m}{\alpha+\beta+1}$: the binomial variance times a factor above 1 that shrinks toward 1 as $\alpha+\beta$ grows.

### Multinomial and Dirichlet
- **Multinomial.** Counts in $k$ categories from $n$ independent draws with category probabilities $\theta_1,\dots,\theta_k$ summing to one. Binomial with more than two outcomes.
- **Dirichlet$(\alpha_1,\dots,\alpha_k)$.** A distribution for a vector of probabilities that sum to one. Density $\propto\prod_j\theta_j^{\alpha_j-1}$; mean of $\theta_j$ is $\alpha_j/\sum\alpha$. Beta with more than two categories; $\alpha_j-1$ earlier counts in category $j$.
- **To draw.** Draw independent $x_j\sim\mathrm{Gamma}(\alpha_j,1)$ and return $x_j/\sum x$.

### Multivariate normal, $\mathrm N(\mu,\Sigma)$
- **Story.** Several quantities that are jointly bell-shaped and may be correlated. Every subset and every conditional is again normal.
- **To draw.** $\mu+Az$ with $AA^T=\Sigma$ (Cholesky factor) and $z$ independent standard normals.

### Wishart and inverse-Wishart
- **Story.** Distributions for a covariance matrix (inverse-Wishart) or a precision matrix (Wishart); the matrix versions of the inverse-chi-square and the gamma.
- **Caution.** The inverse-Wishart links the sizes of the variances to the correlations; a scaled version with separate scale parameters is more flexible.

### LKJ, for a correlation matrix
- **Story.** A distribution over correlation matrices with one parameter $\eta$: $\eta=1$ is uniform over all valid correlation matrices; $\eta>1$ favours weak correlations. Used with separate priors on the standard deviations, which is the flexible alternative to the inverse-Wishart.

### Weibull
- **Story.** A positive quantity, often a waiting time, whose event rate may rise or fall with time; shape 1 gives the exponential.

### Dirichlet process, $\mathrm{DP}(\alpha P_0)$
- **Story.** A distribution over distributions: a best guess $P_0$ and a concentration $\alpha$ that acts as a prior sample size. For any set $B$, $P(B)\sim\mathrm{Beta}\big(\alpha P_0(B),\ \alpha(1-P_0(B))\big)$, so the mean is $P_0(B)$.
- **Update.** After $n$ observations the mean is $\dfrac{\alpha}{\alpha+n}P_0+\dfrac n{\alpha+n}\times$(empirical distribution).
- **Caution.** Its draws are discrete, so it is used as the mixing distribution of a mixture, not as a direct model for continuous data.

### Uniform
- **Story.** Known to lie in an interval, no value favoured. Over the whole line it is improper: usable as a prior only if the posterior comes out proper.

### Logistic and the logit
- **Logit.** $\operatorname{logit}(\theta)=\log\frac{\theta}{1-\theta}$ maps $(0,1)$ to the whole line; its inverse is $\frac{1}{1+e^{-x}}$. The logit is the log odds.
- **Logistic distribution.** The distribution whose cumulative function is the inverse logit; a hidden logistic variable crossing zero gives logistic regression.

---

## 2. Conjugate pairs

| Data model | Unknown | Prior | Posterior | Prior read as |
|---|---|---|---|---|
| $y\sim\mathrm{Bin}(n,\theta)$ | $\theta$ | Beta$(\alpha,\beta)$ | Beta$(\alpha+y,\ \beta+n-y)$ | $\alpha-1$ successes, $\beta-1$ failures |
| $y_i\sim\mathrm{Poisson}(x_i\theta)$ | $\theta$ | Gamma$(\alpha,\beta)$ | Gamma$(\alpha+\sum y_i,\ \beta+\sum x_i)$ | $\alpha-1$ events in exposure $\beta$ |
| $y_i\sim\mathrm{Expon}(\theta)$ | $\theta$ | Gamma$(\alpha,\beta)$ | Gamma$(\alpha+n,\ \beta+\sum y_i)$ | $\alpha-1$ waits totalling $\beta$ |
| $y_i\sim\mathrm N(\theta,\sigma^2)$, $\sigma^2$ known | $\theta$ | $\mathrm N(\mu_0,\tau_0^2)$ | $\mathrm N(\mu_n,\tau_n^2)$, precisions add | $\sigma^2/\tau_0^2$ earlier observations with mean $\mu_0$ |
| $y_i\sim\mathrm N(\theta,\sigma^2)$, $\theta$ known | $\sigma^2$ | Inv-$\chi^2(\nu_0,\sigma_0^2)$ | Inv-$\chi^2\big(\nu_0+n,\ \frac{\nu_0\sigma_0^2+nv}{\nu_0+n}\big)$ | $\nu_0$ observations with mean square $\sigma_0^2$ |
| $y_i\sim\mathrm N(\mu,\sigma^2)$, both unknown | $(\mu,\sigma^2)$ | $\mu\mid\sigma^2\sim\mathrm N(\mu_0,\sigma^2/\kappa_0)$, $\sigma^2\sim$ Inv-$\chi^2(\nu_0,\sigma_0^2)$ | same form with $\kappa_n=\kappa_0+n$, $\nu_n=\nu_0+n$, $\mu_n=\frac{\kappa_0\mu_0+n\bar y}{\kappa_0+n}$ | $\kappa_0$ observations for the mean, $\nu_0$ for the variance |
| Multinomial counts $y_j$ | $(\theta_1..\theta_k)$ | Dirichlet$(\alpha_j)$ | Dirichlet$(\alpha_j+y_j)$ | $\alpha_j-1$ counts in category $j$ |
| $y_i\sim\mathrm N(\mu,\Sigma)$, $\Sigma$ known | $\mu$ | $\mathrm N(\mu_0,\Lambda_0)$ | precision $\Lambda_0^{-1}+n\Sigma^{-1}$, mean the precision-weighted combination | as the scalar case |

where $v=\frac1n\sum(y_i-\theta)^2$. In the two-parameter normal row the posterior scale is $\nu_n\sigma_n^2=\nu_0\sigma_0^2+(n-1)s^2+\frac{\kappa_0n}{\kappa_0+n}(\bar y-\mu_0)^2$: prior sum of squares, data sum of squares, and a term for disagreement between prior mean and sample mean.

With the standard vague prior $p(\mu,\sigma^2)\propto1/\sigma^2$: $\sigma^2\mid y\sim$ Inv-$\chi^2(n-1,s^2)$, $\mu\mid\sigma^2,y\sim\mathrm N(\bar y,\sigma^2/n)$, $\mu\mid y\sim t_{n-1}(\bar y,s^2/n)$.

Predictive distributions that come with the pairs: binomial and beta give the beta-binomial (one trial: probability $\frac{\alpha+y}{\alpha+\beta+n}$); Poisson and gamma give the negative binomial; normal with known variance gives $\mathrm N(\mu_n,\sigma^2+\tau_n^2)$; normal with unknown variance gives a $t$.

---

## 3. Mixture relationships

Each long-tailed or overdispersed distribution is a standard one with an extra layer of randomness. Introducing them this way makes them unsurprising and gives the simulation recipe at once.

| Start with | Let this vary | Get |
|---|---|---|
| $\mathrm N(\mu,V)$ | $V\sim$ Inv-$\chi^2(\nu,\sigma^2)$ | $t_\nu(\mu,\sigma^2)$ |
| $\mathrm{Poisson}(\theta)$ | $\theta\sim\mathrm{Gamma}(\alpha,\beta)$ | negative binomial |
| $\mathrm{Bin}(n,\theta)$ | $\theta\sim\mathrm{Beta}(\alpha,\beta)$ | beta-binomial |
| $\mathrm N(\theta,\sigma^2)$ | $\theta\sim\mathrm N(\mu,\tau^2)$ | $\mathrm N(\mu,\sigma^2+\tau^2)$ |
| one of $H$ component distributions | a hidden label | finite mixture |

The extra layer can only add spread. If data are less spread out than the base model, these are the wrong tools.

---

## 4. Kernels to recognise at sight

| What is left as a function of $\theta$ | It is |
|---|---|
| $\theta^{a-1}(1-\theta)^{b-1}$ on $(0,1)$ | Beta$(a,b)$ |
| $\theta^{a-1}e^{-b\theta}$ on $\theta>0$ | Gamma$(a,b)$ |
| $\theta^{-(a+1)}e^{-b/\theta}$ on $\theta>0$ | Inv-gamma$(a,b)$ |
| $\exp(-\tfrac12a\theta^2+b\theta)$ | $\mathrm N(b/a,\ 1/a)$ |
| $\exp\big(-\frac{(\theta-m)^2}{2v}\big)$ | $\mathrm N(m,v)$ |
| $\prod_j\theta_j^{a_j-1}$ with $\sum\theta_j=1$ | Dirichlet$(a_1..a_k)$ |
| $\big(1+\frac{(\theta-m)^2}{\nu s^2}\big)^{-(\nu+1)/2}$ | $t_\nu(m,s^2)$ |

The fourth row is completing the square once and for all: collect the coefficient of $\theta^2$ (that is minus half the precision) and of $\theta$ (that is precision times mean).

---

## 5. Useful identities

- $\mathrm E(u)=\mathrm E\big(\mathrm E(u\mid v)\big)$.
- $\mathrm{var}(u)=\mathrm E\big(\mathrm{var}(u\mid v)\big)+\mathrm{var}\big(\mathrm E(u\mid v)\big)$.
- Change of variable: if $\phi=f(\theta)$ is one-to-one, $p_\phi(\phi)=p_\theta(\theta)\,\big|\tfrac{d\theta}{d\phi}\big|$. Example: a flat prior on $\log\sigma$ is $p(\sigma)\propto1/\sigma$ and $p(\sigma^2)\propto1/\sigma^2$.
- Combining two independent normal pieces of information about the same quantity, $\mathrm N(m_1,v_1)$ and $\mathrm N(m_2,v_2)$: precision $1/v_1+1/v_2$, mean $\dfrac{m_1/v_1+m_2/v_2}{1/v_1+1/v_2}$.
- Conditional of a joint normal: $\mathrm E(U\mid V)=\mathrm E(U)+\mathrm{cov}(U,V)\,\mathrm{var}(V)^{-1}(V-\mathrm E V)$ and $\mathrm{var}(U\mid V)=\mathrm{var}(U)-\mathrm{cov}(U,V)\,\mathrm{var}(V)^{-1}\mathrm{cov}(V,U)$. The whole of Gaussian-process prediction is this line.
- Sums: independent Poissons add their rates; independent binomials with the same $\theta$ add their $n$; independent gammas with the same rate add their shapes; independent normals add means and variances.
- $\mathrm E(x^2)=(\mathrm Ex)^2+\mathrm{var}(x)$, needed whenever an expectation of a square appears (E-steps).
- Choosing a beta from a mean $m$ and variance $v$: $\alpha+\beta=\dfrac{m(1-m)}v-1$, then $\alpha=m(\alpha+\beta)$.
- Inverse-cdf sampling: if $U$ is uniform on $(0,1)$ then $F^{-1}(U)$ has distribution function $F$. On a grid: cumulate the probabilities and find where $U$ falls.

---

## 6. How to draw from each

Every recipe is the distribution's story run forward, which is why giving the recipe is a good way to introduce the distribution.

| To draw | Do |
|---|---|
| Exponential, rate $\beta$ | $-\log(U)/\beta$ with $U$ uniform on $(0,1)$ |
| $\chi^2_\nu$ | a Gamma$(\nu/2,\ 1/2)$; for whole $\nu$, the sum of $\nu$ squared standard normals |
| Scaled Inv-$\chi^2(\nu,s^2)$ | $\nu s^2/X$ with $X\sim\chi^2_\nu$ |
| $t_\nu(\mu,\sigma^2)$ | $\mu+\sigma z\sqrt{\nu/X}$ with $z$ standard normal and $X\sim\chi^2_\nu$ |
| Beta$(\alpha,\beta)$ | $\dfrac{x_1}{x_1+x_2}$ with $x_1\sim$ Gamma$(\alpha,1)$, $x_2\sim$ Gamma$(\beta,1)$ |
| Dirichlet | independent gammas divided by their sum |
| Negative binomial | a rate from the gamma, then a Poisson with that rate |
| Beta-binomial | a probability from the beta, then a binomial with it |
| Multivariate normal | $\mu+Az$ with $AA^T=\Sigma$ |
| Wishart, $\nu$ degrees of freedom | $\sum_{i=1}^\nu a_ia_i^T$ with $a_i\sim\mathrm N(0,S)$ |
| Posterior predictive | a parameter from the posterior, then data given it |
| Any density on a grid | normalise, cumulate, find where a uniform draw falls |
