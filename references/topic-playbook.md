# Topic playbook

For each topic: **Big picture** (the one line that places it), **Start with** (the example or contrast to open on), **Formula**, **In words**, **Trick**, **Trap** (what goes wrong or gets misunderstood). Keep to the notation in SKILL.md. Examples named in *italics* are described in `examples.md`.

## Contents

- A. Foundations (1 to 9)
- B. One-parameter models (10 to 17)
- C. Several parameters (18 to 22)
- D. Large samples and the link to classical statistics (23 to 25)
- E. Hierarchical models (26 to 32)
- F. Checking and comparing models (33 to 37)
- G. How the data were collected; decisions (38 to 42)
- H. Computation (43 to 53)
- I. Regression and beyond (54 to 65)

---

## A. Foundations

### 1. What Bayesian inference is
- **Big picture.** Three steps: write a probability model for everything, condition on what was observed, check the result. Everything else is detail of one step.
- **Start with.** A two-value problem where the whole update fits in a table (*carrier status*).
- **In words.** Unknowns get probability distributions; data narrow them. The selling point is the plain reading of the answer: "the unknown is probably in this range".
- **Trap.** Starting with a defence of subjectivity. The practical stance: all statistics relies on idealised models; the test is whether the results hold up.

### 2. Bayes' rule
- **Formula.** $p(\theta\mid y)=\dfrac{p(\theta)\,p(y\mid\theta)}{p(y)}\ \propto\ p(\theta)\,p(y\mid\theta)$, with $p(y)=\sum_\theta p(\theta)p(y\mid\theta)$ or the integral.
- **In words.** New belief is old belief times how well each value explains the data, rescaled to total one. $p(y)$ is only the rescaling.
- **Start with.** A three-row table: prior, likelihood, product, normalised product.
- **Trick.** Odds form: posterior odds $=$ prior odds $\times$ likelihood ratio. With two hypotheses this is a one-line calculation.
- **Trap.** Confusing $p(y\mid\theta)$ with $p(\theta\mid y)$.

### 3. Prior, likelihood, posterior
- **In words.** Prior: what is plausible before these data. Likelihood: the sampling model $p(y\mid\theta)$ read as a function of $\theta$ with $y$ fixed. Posterior: what is plausible after.
- **Trap.** The likelihood is not a probability distribution over $\theta$; it need not integrate to one. Also: "the model" means prior and likelihood together, and the likelihood is as much an assumption as the prior.

### 4. Probability as uncertainty; where the numbers come from
- **Big picture.** Probability measures uncertainty about anything unknown, including one-off things.
- **Start with.** *Football point spreads*: three sources side by side (a guess, raw frequencies, a simple model). Raw frequencies are noisy with few cases; a model smooths them.
- **In words.** Probabilities should be anchored to data where possible, and they can be checked: events given 70% should happen about 70% of the time (*record linkage*).

### 5. Exchangeability
- **In words.** The labels carry no information: before seeing data you would say the same thing about any reordering of the units. It is what ignorance about differences looks like.
- **Start with.** The guessing game in *divorce rates*: eight unnamed states (exchangeable); then you learn one is Nevada (no longer).
- **Formula.** Usual way to build it: $y_i$ independent given $\theta$, $\theta$ unknown. So exchangeable is not the same as independent: seeing some values tells you about the rest.
- **Trap.** "But the units really differ" is not an objection. Differences are what the distribution describes. The valid point is: if you *know* something that distinguishes units, put it in as a covariate or a group.

### 6. Prediction: prior predictive and posterior predictive
- **Formula.** $p(y)=\int p(\theta)p(y\mid\theta)\,d\theta$ before data; $p(\tilde y\mid y)=\int p(\tilde y\mid\theta)\,p(\theta\mid y)\,d\theta$ after.
- **In words.** Predict with every $\theta$ and average, weighted by the plausibility of each.
- **Trick.** Two-step simulation: draw $\theta$, then draw $\tilde y$ given it. And the variance law: predictive variance $=$ data noise $+$ parameter uncertainty.
- **Trap.** Plugging in a single best $\theta$ understates the spread.

### 7. Updating one observation at a time
- **In words.** Today's posterior is tomorrow's prior. Processing data in pieces or all at once gives the same answer when the pieces are independent given $\theta$.
- **Start with.** *Carrier status*: add a third son by reusing the previous posterior.

### 8. Summarising a posterior
- **In words.** Mean (average value), median (middle), mode (most likely single value). Always give spread. Default interval: central, from the 2.5% and 97.5% quantiles; report 50% and 95%.
- **Trap.** A highest-density region differs from the central interval when the distribution is skewed or has two humps; with two humps do not force one interval. The mean of a derived quantity can be meaningless (*bioassay* LD50 when the slope could be negative): report a probability and a conditional distribution instead.

### 9. Simulation as the working method
- **In words.** A thousand draws stand in for the density. One row per draw, a column per unknown, extra columns for anything computed from them.
- **Formula.** $\mathrm E(h(\theta)\mid y)\approx\frac1S\sum_s h(\theta^s)$; $\Pr(A\mid y)\approx$ share of draws in $A$.
- **Trick.** A few hundred draws are enough for most summaries; the remaining error is small next to posterior uncertainty.
- **Trap.** Odd extreme draws are information: they point to a problem in the model or the parameterisation.
- **How many draws.** Simulation adds little: with $S$ independent draws the total uncertainty is inflated by $\sqrt{1+1/S}$ (1.005 for $S=100$). A probability is estimated with standard error $\sqrt{p(1-p)/S}$: 0.05 at $S=100$, 0.01 needs 2,500. Medians and central intervals need few draws; extreme quantiles and rare events need many, and even after convergence a 95% endpoint can move noticeably between runs.
- **Rare events.** Do part of the work by formula: average an exact conditional probability over the draws of the other parameters instead of counting hits.

---

## B. One-parameter models

### 10. Binomial data, beta prior
- **Start with.** Flat prior, then generalise. $y\mid\theta\sim\mathrm{Bin}(n,\theta)$.
- **Formula.** $p(\theta\mid y)\propto\theta^{y}(1-\theta)^{n-y}\times\theta^{\alpha-1}(1-\theta)^{\beta-1}$, so $\theta\mid y\sim\mathrm{Beta}(\alpha+y,\ \beta+n-y)$, mean $\dfrac{\alpha+y}{\alpha+\beta+n}$.
- **In words.** Add successes to $\alpha$, failures to $\beta$. The mean is a weighted average of the prior mean $\alpha/(\alpha+\beta)$ and the sample proportion $y/n$, with weights $\alpha+\beta$ and $n$.
- **Trick.** Kernel recognition; pseudo-counts. With a flat prior the predictive probability of a success is $(y+1)/(n+2)$, never exactly 0 or 1.
- **Example.** *Placenta praevia births*.

### 11. Normal mean, variance known
- **Start with.** One observation, then $n$ (replace $y$ by $\bar y$ and $\sigma^2$ by $\sigma^2/n$).
- **Formula.** Prior $\theta\sim\mathrm N(\mu_0,\tau_0^2)$. Posterior $\mathrm N(\mu_n,\tau_n^2)$ with
 $$\frac1{\tau_n^2}=\frac1{\tau_0^2}+\frac n{\sigma^2},\qquad \mu_n=\frac{\mu_0/\tau_0^2+n\bar y/\sigma^2}{1/\tau_0^2+n/\sigma^2}.$$
- **In words.** Precision is one over variance. Precisions add; the mean is the precision-weighted average.
- **Trick.** Complete the square once, then never again: quote "precisions add". Predictive: $\tilde y\mid y\sim\mathrm N(\mu_n,\ \sigma^2+\tau_n^2)$ by the variance law.
- **Trap.** Mixing up $\sigma^2$ (spread of data) and $\tau^2$ (uncertainty about the mean).

### 12. Normal variance, mean known
- **Formula.** With $v=\frac1n\sum(y_i-\theta)^2$: prior $\sigma^2\sim\text{Inv-}\chi^2(\nu_0,\sigma_0^2)$ gives posterior $\text{Inv-}\chi^2\!\left(\nu_0+n,\ \dfrac{\nu_0\sigma_0^2+nv}{\nu_0+n}\right)$.
- **In words.** The prior is worth $\nu_0$ observations with average squared deviation $\sigma_0^2$; degrees of freedom add and the scale is a weighted average.

### 13. Poisson and exponential with a gamma prior
- **Formula.** Counts $y_i\sim\mathrm{Poisson}(x_i\theta)$ with exposures $x_i$, prior $\mathrm{Gamma}(\alpha,\beta)$: posterior $\mathrm{Gamma}(\alpha+\sum y_i,\ \beta+\sum x_i)$. Waiting times $y_i\sim\mathrm{Expon}(\theta)$: posterior $\mathrm{Gamma}(\alpha+n,\ \beta+\sum y_i)$.
- **In words.** Add events to the shape, exposure (or total time) to the rate. Posterior mean $(\alpha+\sum y)/(\beta+\sum x)$: events over exposure, with the prior's pseudo-events and pseudo-exposure included.
- **Trick.** The predictive distribution of a count is negative binomial: a Poisson whose rate is uncertain.
- **Example.** *Cancer map* for why small exposures need the prior.

### 14. Conjugacy
- **In words.** A prior is conjugate when it has the same shape in $\theta$ as the likelihood, so multiplying keeps you in the same family and only the parameters update.
- **Order.** Do one example with a flat prior first; introduce conjugacy second, as a generalisation the learner has already seen work.
- **Trap.** Conjugacy is a convenience and a building block, not a requirement. A non-conjugate prior is no new idea, only more computing (a grid will do for one parameter). Exponential families and sufficient statistics are the general reason conjugacy exists; mention in one line unless asked.

### 15. Noninformative, improper and Jeffreys priors
- **In words.** An attempt to let the data speak: flat for a location, flat on $\log\sigma$ for a scale ($p(\sigma^2)\propto1/\sigma^2$). Improper means it does not integrate to one; it is the limit of a very flat proper prior.
- **Formula.** Jeffreys: $p(\theta)\propto\sqrt{J(\theta)}$ with $J$ the Fisher information; chosen so the rule gives the same answer whatever scale you write $\theta$ on. Binomial: Beta$(\tfrac12,\tfrac12)$.
- **Trap.** Flat on one scale is not flat on another, so no prior is "noninformative" in general. An improper prior can give an improper posterior; that must be checked. If the choice among vague priors changes the answer, the data are weak and real information should go in.

### 16. Weakly informative and informative priors
- **In words.** Weakly informative: a proper prior that deliberately says less than you know, just enough to rule out absurd values and keep estimates stable. Informative: built from earlier data or subject knowledge.
- **How to build one.** Fix the centre from what is known, then widen or tune the spread until the tails match what is plausible. On the logit scale with predictors on a common scale, a change of 5 takes a probability from about 8% to 92%, and a change of 10 is beyond anything plausible; a prior can say so.
- **Trap.** A "vague" uniform can be strongly informative in the wrong direction (uniform on $[0,1]$ for the prevalence of a rare disease). Always look at the prior on the scale of the quantity.

### 17. One parameter, any prior: the grid
- **Recipe.** Choose a fine grid over the plausible range; compute log prior plus log likelihood at each point; subtract the maximum; exponentiate; normalise to sum to one; sample grid points with those probabilities.
- **Trap.** Grid too narrow (misses mass) or too coarse (misses the peak). Working without logs causes overflow.

---

## C. Several parameters

### 18. Nuisance parameters and marginal posteriors
- **Big picture.** Get the joint posterior of everything; then ignore what you do not care about.
- **Formula.** $p(\theta_1\mid y)=\int p(\theta_1\mid\theta_2,y)\,p(\theta_2\mid y)\,d\theta_2$.
- **In words.** The marginal is an average of conditional posteriors, weighted by the posterior of the nuisance parameter. With draws: look at one column.

### 19. Normal data, mean and variance both unknown
- **Start with.** "Given $\sigma^2$ we already know the answer for $\mu$."
- **Formula** (prior $p(\mu,\sigma^2)\propto1/\sigma^2$): $\sigma^2\mid y\sim\text{Inv-}\chi^2(n-1,s^2)$; $\mu\mid\sigma^2,y\sim\mathrm N(\bar y,\sigma^2/n)$; hence $\mu\mid y\sim t_{n-1}(\bar y,\ s^2/n)$ and $\tilde y\mid y\sim t_{n-1}\!\big(\bar y,\ (1+\tfrac1n)s^2\big)$.
- **In words.** The $t$ appears because we average a normal over our uncertainty about its variance. This is the classical $t$ interval, reached from the other side.
- **Trick.** To simulate: draw $\sigma^2$, then $\mu$.
- **Example.** *Speed of light*, including its sting: the true value is outside the interval because the model ignored the outliers.

### 20. Multinomial data, Dirichlet prior
- **Formula.** Counts $(y_1,\dots,y_k)$, prior Dirichlet$(\alpha_1,\dots,\alpha_k)$, posterior Dirichlet$(\alpha_1+y_1,\dots,\alpha_k+y_k)$.
- **In words.** The many-category version of beta and binomial: add each count to its own parameter.
- **Trick.** For a contrast such as $\theta_1-\theta_2$, draw from the Dirichlet and compute it per draw (*pre-election poll*).

### 21. Multivariate normal; covariance matrices
- **In words.** The same as the univariate results with matrices: precision matrices add, the mean is the precision-weighted combination. For an unknown covariance the conjugate prior is the inverse-Wishart; it ties the variances and correlations together too tightly, so a scaled version (separate scale parameters times a correlation-like matrix) is preferred.
- **Trap.** Present as reference material; do not derive unless asked.

### 22. Two parameters without conjugacy
- **Example.** *Bioassay* (logistic dose-response).
- **Recipe.** Rough estimate from a standard fit; 2-D grid wide enough to hold the mass; contour plot; sample ($\alpha$ from its marginal, $\beta$ given $\alpha$, add jitter); compute derived quantities per draw.
- **In words.** Show how the model was reached by rejecting simpler ones: a separate probability per dose ignores dose; linear in dose leaves $[0,1]$; so use the logit.

---

## D. Large samples and the link to classical statistics

### 23. Normal approximation (Laplace)
- **Formula.** $p(\theta\mid y)\approx\mathrm N\big(\hat\theta,\ [I(\hat\theta)]^{-1}\big)$ where $\hat\theta$ is the posterior mode and $I(\theta)=-\dfrac{d^2}{d\theta^2}\log p(\theta\mid y)$.
- **In words.** Fit a parabola to the log posterior at its peak. Peak gives the centre; sharpness of the peak gives the precision.
- **Trick.** Transform first ($\log$, logit) so the shape is closer to symmetric. Laplace's method for an integral is the same parabola applied to the integrand.
- **Trap.** Poor with small samples, skewness, boundaries or several modes. Show the failure concretely (*bioassay*: probability the slope is positive 0.95 by the approximation, over 0.999 exactly).

### 24. Large-sample behaviour and when it fails
- **In words.** With more data the posterior narrows around the true value, becomes normal, and forgets the prior: the likelihood is a product of $n$ factors and the prior is one. If the model family is wrong, it settles on the member closest to the truth.
- **Consequence.** Much data: do not agonise over the prior. Little data: the prior is part of the model and matters.
- **Fails when.** Parameters the data cannot identify; parameters multiplying with the data; interchangeable labels; likelihood unbounded (a mixture component's variance going to zero); improper posterior; prior that excludes the truth; truth on a boundary; and in the far tails.
- **Why it concentrates (sketch).** Compare any value $\theta$ with the best one $\theta_0$: the log posterior ratio is a fixed prior term plus a sum of $n$ independent terms $\log\frac{p(y_i\mid\theta)}{p(y_i\mid\theta_0)}$, each with negative mean. By the law of large numbers the sum goes to $-\infty$, so every other value loses. (Derivation 14.)

### 25. Bayes and classical methods
- **Same answer.** Large samples; flat priors in simple models (the $t$ interval, least squares). The maximum likelihood estimate is the posterior mode under a flat prior; a penalised estimate is a posterior mode under the prior whose log is the penalty.
- **Intervals.** A 95% posterior interval says the unknown is in it with probability 0.95 given the data and model. A 95% confidence interval says the procedure covers the truth in 95% of repeated datasets. Often numerically equal; the readings differ.
- **Tests.** For a continuous parameter, "is $\theta$ exactly 0?" is rarely the real question. Replace by "what is the posterior of $\theta$?" Tiny example: one observation $y=1$ from $\mathrm N(\theta,1)$, flat prior: not "significant", yet $\Pr(\theta>0\mid y)=0.84$.
- **Unbiasedness.** The posterior mean is pulled toward the prior mean. That is regression to the mean, and it is the sensible prediction (*mothers and daughters*).
- **Many comparisons.** A hierarchical model pulls noisy differences together, which answers the concern without a correction procedure.
- **Stance.** Frequency properties (coverage in repeated use) are a fair way to evaluate a Bayesian method. Avoid tribal language.

---

## E. Hierarchical models

### 26. Why hierarchical models; the three kinds of estimate
- **Big picture.** Many related parameters (one per school, hospital, county, study). Too few parameters cannot fit; many unrelated ones overfit. Treat the parameters as draws from a common population distribution and learn that distribution from all groups.
- **Start with.** Ask what estimate is sensible for one group: its own data only (no pooling), one value for everyone (complete pooling), or between. Show the absurd statement each extreme leads to (*eight schools*).
- **In words.** Each group borrows strength from the others. Groups with little data borrow more.

### 27. Building one: population distribution and hyperprior
- **Formula.** $y_j\mid\theta_j\sim p(y_j\mid\theta_j)$; $\theta_j\mid\phi\sim p(\theta\mid\phi)$; $\phi\sim p(\phi)$. Joint posterior $p(\theta,\phi\mid y)\propto p(\phi)\,p(\theta\mid\phi)\,p(y\mid\theta)$.
- **Start with.** "Where does the prior come from?" Estimate it from the other groups (*rat tumours*, first pass). Then list what is wrong with stopping there: the data are used twice, and the uncertainty in the estimated prior is ignored. The cure is to give $\phi$ its own prior and analyse everything jointly.
- **Thought experiment.** Two groups with identical data: if you learned the true value for one was lower than expected, you would lower your guess for the other. So the parameters must be dependent in the posterior.
- **Naming.** "Empirical Bayes" is the estimate-the-prior shortcut; treat it as an approximation to the full analysis.

### 28. The normal hierarchical model
- **Model.** $y_j\mid\theta_j\sim\mathrm N(\theta_j,\sigma_j^2)$ with $\sigma_j$ known; $\theta_j\sim\mathrm N(\mu,\tau^2)$.
- **Formulas.**
 $$\theta_j\mid\mu,\tau,y\sim\mathrm N(\hat\theta_j,V_j),\quad \hat\theta_j=\frac{y_j/\sigma_j^2+\mu/\tau^2}{1/\sigma_j^2+1/\tau^2},\quad V_j=\frac1{1/\sigma_j^2+1/\tau^2}$$
 $$\mu\mid\tau,y\sim\mathrm N(\hat\mu,V_\mu),\quad \hat\mu=\frac{\sum_j y_j/(\sigma_j^2+\tau^2)}{\sum_j 1/(\sigma_j^2+\tau^2)},\quad V_\mu^{-1}=\sum_j\frac1{\sigma_j^2+\tau^2}$$
 $$p(\tau\mid y)\propto p(\tau)\,V_\mu^{1/2}\prod_j(\sigma_j^2+\tau^2)^{-1/2}\exp\!\Big(-\frac{(y_j-\hat\mu)^2}{2(\sigma_j^2+\tau^2)}\Big)$$
- **In words.** The first line is topic 11 again: each group's estimate is a precision-weighted average of its own data and the population mean. $\tau$ is the dial: $\tau=0$ complete pooling, $\tau=\infty$ no pooling.
- **Trick.** Simulate in the order $\tau$ (one-dimensional grid), then $\mu$, then each $\theta_j$. Plot $\mathrm E(\theta_j\mid\tau,y)$ against $\tau$ under the posterior of $\tau$: the picture of partial pooling.
- **Trap.** Plugging in the single best $\tau$, especially when it is zero: that claims all groups are identical. Average over $\tau$.

### 29. Hierarchical model for proportions
- **Model.** $y_j\sim\mathrm{Bin}(n_j,\theta_j)$, $\theta_j\sim\mathrm{Beta}(\alpha,\beta)$, prior on $(\alpha,\beta)$. Then $\theta_j\mid\alpha,\beta,y\sim\mathrm{Beta}(\alpha+y_j,\beta+n_j-y_j)$.
- **Trick.** Put the hyperparameters on a natural scale before choosing a prior or a grid: $\operatorname{logit}\frac{\alpha}{\alpha+\beta}$ (the population mean) and $\log(\alpha+\beta)$ (the "prior sample size").
- **Trap.** A flat-looking hyperprior can give an improper posterior, and cutting it off at a huge finite value does not repair it. Check that contours close.

### 30. Meta-analysis
- **In words.** The same normal hierarchical model with studies as groups. Summarise each study by an estimate and standard error on a scale where the normal approximation is good (log odds ratio).
- **Three questions.** The average effect $\mu$; the effect in one of the studies $\theta_j$; the effect in a new study $\tilde\theta$. The last is usually what a decision needs and is the most uncertain.
- **Trap.** A pooled analysis assumes $\tau=0$ exactly and gives an interval that is too narrow (*beta-blocker trials*).

### 31. Priors for the group-level standard deviation
- **In words.** With many groups almost any reasonable prior works. With few, it matters.
- **Facts.** Uniform on $\tau$: works with a moderate number of groups (eight is enough); the posterior is proper only with three or more. Uniform on $\log\tau$: improper posterior, because data can never rule out $\tau=0$. Inverse-gamma$(\epsilon,\epsilon)$ on $\tau^2$: not noninformative, the answer depends on $\epsilon$. Few groups: half-Cauchy or half-$t$ with scale a little above the largest plausible value.
- **Trick.** Overlay the prior on the posterior on the scale of $\tau$; if the posterior just copies the prior where the likelihood is flat, the prior is driving the result.

### 32. Predicting in an existing group and in a new group
- **In words.** Existing group: use that group's $\theta_j$ draws, then draw data. New group: first draw a new $\tilde\theta$ from the population distribution using the hyperparameter draws, then draw data. The second is wider.

---

## F. Checking and comparing models

### 33. Model checking and posterior predictive checks
- **Big picture.** Step 3. The question is not "is the model true?" (it is not) but "do its flaws change the conclusions we care about?"
- **Two kinds.** Do the inferences make sense against what is known? Does data simulated from the fitted model look like the real data?
- **Recipe.** For each posterior draw $\theta^s$ simulate a dataset $y^{\text{rep},s}$. Compare with $y$ by eye (real data beside a dozen replications, same layout) and by a test quantity $T$.
- **Formula.** $p$-value $=\Pr\big(T(y^{\text{rep}},\theta)\ge T(y,\theta)\mid y\big)$, estimated by the share of draws.
- **In words.** Near 0 or 1: the model does not reproduce that feature. It is a probability about replications, not the probability that the model is true.
- **Choosing $T$.** A feature that matters for the use and that the model was not fitted to directly. A statistic the model fits by construction (the sample mean and variance under a normal model) will always pass and tests nothing (*speed of light*: use the minimum).
- **Trap.** Treating it as accept or reject. A model can be fine for one purpose and wrong for another; the size of the misfit matters more than the $p$-value; no multiplicity correction is wanted because the aim is to learn where the model fails.
- **Also.** Residual plots use one posterior draw of the parameters; for discrete outcomes average the residuals in bins so a pattern can be seen. Pointwise checks $p(\tilde y_i\mid y)$ and their leave-one-out versions show whether the data are more or less spread out than the model expects. Replications depend on how the data were collected (a stopping rule, say) even when the posterior itself does not.
- **Realised discrepancies.** $T$ may depend on parameters too. Plot $T(y,\theta^s)$ against $T(y^{\text{rep},s},\theta^s)$, one point per draw; if the cloud sits off the 45-degree line the model misses that feature (*election forecasting*).
- **Full cycle to show.** Check, find a misfit, expand the model with something that has substantive meaning, check again, and report honestly that the misfit is smaller but not gone (*reaction times*).

### 34. Sensitivity analysis
- **In words.** Refit under other reasonable assumptions (another prior, $t$ in place of normal) and see whether the conclusion moves. Medians are steadier than means and extreme quantiles; interpolation is safer than extrapolation.
- **Structure.** List the model's assumptions one by one; say which are justified by the design and which are conveniences; test the conveniences (*eight schools*).
- **Cheap version.** Reuse existing draws: weight each by (new model density) / (old model density), which is just the factor that changed, and resample. Wildly varying weights are themselves a sign that the conclusion is sensitive.
- **Scope the claim.** State which summaries were found insensitive (say, medians and 95% intervals) and which were not examined (far tails).

### 35. Predictive accuracy: AIC, DIC, WAIC, cross-validation
- **The one fact.** A model predicts the data it was fitted to better than it will predict new data, even when it is the right model. Every criterion is an attempt to correct for that.
- **Yardstick.** The log of the predictive density at the value that occurred (the log score). Squared error is the same thing for a normal model with fixed variance.
- **Formulas.** Fit to the data at hand: $\text{lppd}=\sum_i\log\Big(\frac1S\sum_s p(y_i\mid\theta^s)\Big)$. Corrections for the expected out-of-sample value: AIC $\log p(y\mid\hat\theta_{\text{mle}})-k$; WAIC $\text{lppd}-p_{\text{WAIC}}$ with $p_{\text{WAIC}}=\sum_i\mathrm{var}_s\big(\log p(y_i\mid\theta^s)\big)$; leave-one-out cross-validation $\sum_i\log p(y_i\mid y_{-i})$. Multiply by $-2$ for the deviance scale.
- **In words.** The subtracted term is an effective number of parameters: how much the model bent to fit. With priors or hierarchical structure it is smaller than the raw count, because pooled parameters are not free.
- **Trap.** All are estimates and right only on average. Use them to see what a more complex model bought, not as an automatic selector (*eight schools* three-model table: best raw fit is no pooling; after correction it is not).
- **DIC.** Plug in the posterior mean: $\log p(y\mid\hat\theta_{\text{Bayes}})-p_{\text{DIC}}$, $p_{\text{DIC}}=2\big(\log p(y\mid\hat\theta_{\text{Bayes}})-\mathrm E_{\text{post}}\log p(y\mid\theta)\big)$. Unreliable when the mean summarises the posterior badly. **BIC** ($-2\log p(y\mid\hat\theta)+k\log n$) has a different aim: approximating the marginal likelihood, not predictive accuracy.
- **Reading the effective number of parameters.** A parameter counts 1 if the data alone determine it, 0 if the prior fixes it, and a fraction in between. It can depend on the data: a mean constrained to be positive counts about one half when the estimate is near zero.
- **Leave-one-out versus WAIC.** Leave-one-out predicts point $i$ without using $y_i$; WAIC predicts at an already-observed point. They differ in hierarchical and other flexible models. What counts as "new data" (same groups or new groups) changes the answer and is a choice.
- **How big is a difference?** Calibrate with a toy: predicting 60/40 correctly instead of 50/50 gains about 0.02 per observation, so 20 with $n=1000$ and 2 with $n=10$. Differences of a point or two are noise.
- **Selection bias.** Picking the best of many models by these scores overfits the scores themselves.

### 36. Bayes factors
- **Formula.** $\dfrac{p(H_2\mid y)}{p(H_1\mid y)}=\dfrac{p(H_2)}{p(H_1)}\times\dfrac{p(y\mid H_2)}{p(y\mid H_1)}$, where $p(y\mid H)=\int p(\theta\mid H)\,p(y\mid\theta,H)\,d\theta$.
- **In words.** How much better one model predicted the observed data than the other, averaging each over its own prior.
- **Works well.** Truly discrete alternatives (*carrier status* is one).
- **Trap.** For continuous models the marginal likelihood depends strongly on the width of the prior, a part of the model that is usually arbitrary; with an improper prior it is undefined. State this plainly when a learner's course uses Bayes factors, without dismissing the tool.
- **Show the failure.** *Eight schools*, no pooling against complete pooling: with flat priors the factor is undefined; with $\mathrm N(0,A^2)$ priors it depends on the arbitrary $A$ and on the number of schools. Features with no scientific meaning drive the answer, and the continuous model in $\tau$ avoids the question.

### 37. Model expansion instead of model choice
- **In words.** Rather than pick between two models, build one that contains both with a parameter that slides between them ($\tau$ between pooling and no pooling; degrees of freedom between normal and long-tailed). The data then say where on the slide to be, with uncertainty.
- **Cautionary example.** *Municipal populations*: three models in a row, the one that looks best fails a check on the quantity of interest.
- **Better fit is not a better answer.** In the same example a second sample makes the better-fitting model produce absurd totals, because a total depends on the far tail, which the data cannot inform. Adding what is known (an upper bound) repairs it. The median, by contrast, is estimated well by every model. Robustness is a joint property of the data, the model and the question asked.
- **Many predictors.** Keep them all, in batches with shrinkage, instead of deciding in or out.

---

## G. How the data were collected; decisions

### 38. Design matters: ignorability
- **Big picture.** How the data came to be observed is part of the model.
- **Device.** Imagine the complete data (a census; every unit under every treatment; nothing censored). Model that, then model which part you got to see, with an indicator $I$.
- **In words.** A design is ignorable when, given the covariates you condition on, which values you see tells you nothing more about the unseen ones. Random sampling and randomised assignment guarantee it. Rule: include in the model every variable used in the design (strata, clusters, blocks).
- **Start with.** Someone hands you ten rolls of a die, all sixes. It matters whether these were the only ten rolls, the sixes picked out of sixty, or rolling continued until ten sixes had appeared. Same data, different conclusions.
- **Vocabulary.** Missing completely at random: missingness unrelated to anything. Missing at random: it depends only on things that were observed. Otherwise nonignorable. With income sometimes unreported: the same chance for everyone; a chance that depends on age (recorded); a chance that depends on the income itself.
- **Design types.** Ignorable and known (simple random sample, completely randomised experiment); ignorable given covariates (strata, blocks: put them in the model); nonignorable but known (censoring, rounding); nonignorable and unknown (most observational data).
- **Trap.** Ignorability is not enough without overlap. A sample of people passing one street corner can be written as ignorable given "passed by", but there are no data on those who did not.

### 39. Surveys and finite populations
- **Recipe.** Draw $\theta$; draw the unsampled units; compute the population quantity; repeat. Stratified sample: model each stratum (hierarchically if many), then weight by known population sizes. That weighting step, applied to many small cells estimated with partial pooling, is multilevel regression and poststratification.
- **Clusters.** One level of parameters per level of sampling. Inference must cover the clusters that were not sampled, by drawing new cluster parameters from the population distribution. If selection depended on cluster size, size goes in the model.
- **Small trap.** A flat prior in every stratum adds pseudo-counts in every stratum; with many strata they add up.

### 40. Experiments and observational studies
- **In words.** Each unit has an outcome under each treatment; only one is seen. A causal effect is the difference; inference fills in the unseen outcomes. Randomisation makes the two groups alike, so the answer hardly depends on the model. In observational data the groups differ, so the answer can depend heavily on the form of the adjustment model; say so.
- **Why randomise if we condition on the data anyway.** It makes the answer insensitive to the model; it allows the model to be checked; a fixed systematic design ties every analysis to one untestable assumption; and it stops assignment from following something unrecorded.
- **Do not adjust for consequences of the treatment.** Conditioning on a variable the treatment affects hides part of the effect.
- **Noncompliance.** Assigned and received treatment differ. The effect of assignment (intention to treat) is estimated directly. If assignment has no effect on those who would not comply (exclusion restriction), the effect among compliers is the intention-to-treat effect divided by the proportion of compliers: the instrumental-variables estimate. The Bayesian version treats each control's compliance type as missing data and can relax the restriction.

### 41. Censoring and truncation
- **Start with.** One scenario told several ways (*weighings on a scale*): same numbers, different rules for what gets recorded, different posteriors.
- **In words.** Censored: we know a value exists and that it is beyond a limit; it contributes the probability of being beyond the limit. Truncated: such values are never recorded at all, so we do not know how many there were; each recorded value is divided by the probability of being recordable.
- **Likelihood pieces** (object of weight $\theta$, readings $\mathrm N(\theta,1)$, limit 200): a recorded reading contributes its normal density; a censored one contributes $\Phi(\theta-200)$; under truncation each recorded reading contributes its density divided by $\Phi(200-\theta)$. With an unknown limit $\phi$ the censored factors become $\Phi(\theta-\phi)$ and $\theta$, $\phi$ must be inferred together.

### 42. Decision analysis
- **Recipe.** List actions; list outcomes; give each outcome a cost or utility; average the utility of each action over the posterior predictive distribution; choose the best. Several stages: draw the tree and work backwards.
- **Formula.** Choose $d$ to maximise $\mathrm E\big(U(d,\tilde y)\mid y\big)$.
- **In words.** Inference gives probabilities; the decision also needs what you care about. Deciding whether to measure first is the same calculation with one more branch (*radon*).
- **Information has value only if it can change the decision.** If the best action is the same whatever a test shows, the test is worth nothing, however informative it is (*treatment choice*).
- **Not significant is not zero.** An effect whose interval includes zero still enters the expected-utility calculation with its whole distribution.
- **Good data calibrating bad data.** A few accurate measurements and many biased ones go into one model with an indicator for the biased kind (*radon*). The resulting prediction for a unit is that unit's prior; a new measurement updates it.

---

## H. Computation

### 43. The overall picture
- **Big picture.** Two jobs: draws of $\theta$ from the posterior, then draws of $\tilde y$ given them. We only ever need the posterior up to a constant.
- **Menu, simplest first.** Closed form; grid; factor and draw in order; rejection sampling; importance sampling; Gibbs; Metropolis; Hamiltonian Monte Carlo; and fast approximations (mode, normal, variational, EP).
- **Habits.** Rough estimate first. Work with logs. Build up from a simpler model and watch for unexpected changes.
- **Trap.** "Up to a constant" means a factor free of every unknown. A normalising factor that depends on a parameter (the $1/\sigma$ of a normal; the constant of a population distribution that depends on hyperparameters) must be kept.
- **One family.** EM, Gibbs and variational Bayes share one skeleton: cycle through blocks of unknowns, updating each given the current state of the rest. EM plugs in an expectation and maximises; Gibbs draws; variational Bayes updates a distribution. Having derived the conditionals for one, the others are small changes.

### 44. Rejection and importance sampling
- **Rejection.** Draw from an easy distribution $g$ that, scaled up by $M$, sits above the target everywhere; keep a draw with probability target$/(M g)$. Picture: throwing darts under the envelope and keeping those under the target curve.
- **Importance.** Draw from $g$, weight each draw by $w=q(\theta\mid y)/g(\theta)$, and use weighted averages: $\mathrm E(h)\approx\sum w_sh(\theta^s)/\sum w_s$.
- **Trap.** If $g$ has thinner tails than the target, a few huge weights dominate. Look at the weights; an effective sample size $1/\sum\tilde w_s^2$ (normalised weights) says how many draws you really have.
- **Rule.** The approximation should have heavier tails than the target (a $t$ for a normal), never lighter.
- **Importance resampling.** Draw many from $g$, then resample a smaller set without replacement with probabilities proportional to the weights: equal-weight draws, useful as starting points.

### 45. Gibbs sampling
- **In words.** Take turns. Update each parameter by drawing it from its distribution given the current values of all the others. Repeat.
- **When.** Each conditional is a known distribution (conditionally conjugate models, the hierarchical normal model).
- **Picture.** A staircase path across the posterior. Strong correlation between parameters means small steps and slow progress; reparameterise.

### 46. Metropolis and Metropolis-Hastings
- **Recipe.** Start somewhere. Propose a jump from a symmetric distribution around the current point. Compute $r=\dfrac{p(\theta^*\mid y)}{p(\theta^{t-1}\mid y)}$. If $r\ge1$ move; otherwise move with probability $r$; if not, stay, and the repeated value counts as a draw.
- **In words.** A hill climber that sometimes steps down: always accepts uphill, accepts downhill in proportion to how far down. Only a ratio is needed, so the unknown constant cancels.
- **Hastings.** For a non-symmetric proposal $J$: $r=\dfrac{p(\theta^*\mid y)/J(\theta^*\mid\theta^{t-1})}{p(\theta^{t-1}\mid y)/J(\theta^{t-1}\mid\theta^*)}$. Gibbs is the special case that is always accepted.
- **Tuning.** Jumps too small: accepts everything, goes nowhere. Too large: rejects everything. Aim for roughly 20 to 45% acceptance (lower in more dimensions).
- **Relatives.** Gibbs and Metropolis steps can be mixed, one block of parameters at a time. Slice sampling draws uniformly from the region under the density curve. Reversible-jump samplers move between models with different numbers of parameters.
- **Scale.** For a roughly normal target in $d$ dimensions, proposals shaped like the target and scaled by about $2.4/\sqrt d$; acceptance near 0.44 for one parameter and 0.23 for many.
- **Adapt only during warm-up.** Tuning that depends on past draws changes the stationary distribution; tune first, then freeze and sample.

### 47. Has it converged? Warm-up, $\hat R$, effective sample size
- **Two problems.** The chain may not yet have reached the posterior; and successive draws are correlated, so they carry less information than independent ones.
- **Practice.** Run several chains from spread-out starts. Discard the first half as warm-up. Split each remaining chain in two. Compare variation between chains with variation within.
- **Formula.** $\hat R=\sqrt{\widehat{\mathrm{var}}^+/W}$, $\widehat{\mathrm{var}}^+=\frac{n-1}nW+\frac1nB$. Near 1 (below about 1.1): chains agree. Effective sample size $n_{\text{eff}}=mn/(1+2\sum_t\rho_t)$ with $\rho_t$ the autocorrelations.
- **Picture.** Two chains each looking stable but in different places (need between-chain comparison); two chains overlapping but both drifting (need within-chain split).
- **Trap.** $\hat R$ near 1 does not prove convergence. Check every quantity you will report.
- **Recipe in full.** After dropping warm-up and splitting, $m$ sequences of length $n$. $W$ = average within-sequence variance; $B$ = $n$ times the variance of the sequence means. Because starts are spread out, $\widehat{\mathrm{var}}^+$ is too large and $W$ too small early on, so the ratio starts above 1 and falls to 1.
- **How much is enough.** $\hat R$ below 1.1 and an effective sample size of at least ten per chain for every reported quantity; transform skewed or bounded quantities (log, logit) before computing diagnostics.
- **Reading software output.** `se_mean` is simulation error of the mean and shrinks with more draws; `sd` is posterior uncertainty and does not.

### 48. Hamiltonian Monte Carlo and Stan
- **In words.** Random walks zig-zag. HMC gives the point a momentum and lets it roll along the surface of the log posterior, using the gradient, for many small steps; then a Metropolis accept step corrects the numerical error. It travels far per iteration, which matters in many dimensions.
- **Knobs.** Step size, number of steps, mass matrix; Stan sets them during warm-up (the no-U-turn sampler).
- **Trap.** Hierarchical models with a small group-level variance create a funnel shape; the non-centred form ($\theta_j=\mu+\tau\eta_j$, $\eta_j\sim\mathrm N(0,1)$) fixes it. Stan's `normal` takes the standard deviation, not the variance.
- **The algorithm.** (1) Draw momentum $\phi\sim\mathrm N(0,M)$. (2) Repeat $L$ times: half-step $\phi\leftarrow\phi+\tfrac12\epsilon\,\nabla\log p(\theta\mid y)$; full step $\theta\leftarrow\theta+\epsilon M^{-1}\phi$; half-step $\phi$ again. (3) Accept the end point with probability $\min\big(1,\ \tfrac{p(\theta^*\mid y)\,p(\phi^*)}{p(\theta\mid y)\,p(\phi)}\big)$.
- **Picture.** A ball on a surface whose height is minus the log posterior. On the flat it keeps its speed; rolling toward low probability it slows, stops and comes back; toward high probability it speeds up and overshoots. Total energy is nearly conserved, so most end points are accepted.
- **Tuning.** $\epsilon L\approx1$ in units of the posterior scale so one trajectory crosses the distribution; aim for about 65% acceptance; too low means smaller $\epsilon$ and more steps. The no-U-turn sampler stops a trajectory when it starts to turn back.
- **Details that trip people.** A positive parameter is sampled as its log, which adds the log Jacobian ($+\log\tau$) to the log density. Discrete parameters cannot be handled by HMC; sum them out or update them separately. Check a hand-coded gradient against finite differences.

### 49. Helping a sampler move
- **Reparameterise.** Samplers are slow when parameters are strongly dependent. Centre and scale predictors; in hierarchical models write $\theta_j=\mu+\tau\eta_j$.
- **Auxiliary variables.** Add unknowns that make every conditional standard: a variance per observation turns a $t$ model into a normal one; a hidden label turns a mixture into separate simple models.
- **Parameter expansion.** When a group-level variance is near zero the coefficients and the variance trap each other. Adding a redundant multiplier breaks the dependence; the added parameters are not identified, so monitor only the original combinations. It is the rare case where more parameters make sampling faster.
- **Several modes.** Run flattened versions of the posterior alongside the real one and let chains swap (tempering); the flattened ones cross between modes easily.

### 50. Finding modes; EM
- **In words.** A mode is a place to start mapping the posterior, not the goal. It equals a penalised likelihood estimate.
- **EM, told as common sense.** Some unknowns are awkward (missing data, latent variables). Guess the parameters; fill in the awkward parts with their expected values given that guess; re-estimate the parameters as if the fill-ins were real; repeat.
- **Formula.** E-step: $Q(\phi\mid\phi^{\text{old}})=\mathrm E_{\gamma\mid\phi^{\text{old}},y}\big[\log p(\gamma,\phi\mid y)\big]$. M-step: maximise over $\phi$. Each round cannot decrease $p(\phi\mid y)$.
- **Trap.** Finds a local mode: use several starts. A mode on a boundary ($\tau=0$) is a poor summary; the full posterior is not.
- **Newton's method.** $\theta\leftarrow\theta-[L''(\theta)]^{-1}L'(\theta)$ with $L=\log p(\theta\mid y)$: jump to the top of the fitted parabola. Fast near the mode, unreliable from a bad start.
- **Joint mode versus marginal mode.** In hierarchical models the joint mode of everything favours variances that are too small; maximise the marginal posterior of the hyperparameters (this is what EM does), then treat the rest conditionally.
- **Priors for modes only.** If a variance must be summarised by its mode, a prior that is zero at zero and rises linearly (Gamma with shape 2) keeps the estimate off the boundary without contradicting the data. For full posterior inference this is unnecessary.
- **Trick in E-steps.** $\mathrm E(x^2)=(\mathrm E x)^2+\mathrm{var}(x)$; forgetting the variance term is the classic error.

### 51. Variational inference, expectation propagation, INLA
- **Big picture.** Replace the posterior by the closest member of a simple family; faster than simulation, approximate.
- **Variational Bayes.** Family: independent factors, one per parameter. Closeness: $\mathrm{KL}(g\,\|\,p)$. Update: $\log g_j(\theta_j)=\mathrm E_{g_{-j}}\big[\log p(\theta\mid y)\big]+\text{const}$. In words: like Gibbs, cycling through parameters, but each step takes an average instead of a draw and returns a distribution. Tends to understate spread.
- **Expectation propagation.** Split the posterior into prior times one factor per data point. For each factor in turn: take its current approximation out, put the true factor in, match the mean and variance, read off the new approximate factor. Repeat until stable.
- **Contrast to keep.** Variational Bayes factorises over parameters; EP factorises over data.
- **INLA.** A normal approximation for the many latent parameters given a few hyperparameters, combined with a grid over the hyperparameters.
- **General strategy behind these.** Do not approximate the whole joint posterior at once. Approximate the marginal of a few hyperparameters and the conditional of everything else given them, which is often close to normal.
- **Uses.** A quick answer, a starting point for simulation, or a problem too large to simulate.
- **Lower bound.** $\log p(y)=\mathrm E_g\big[\log p(\theta,y)-\log g(\theta)\big]+\mathrm{KL}\big(g\,\|\,p(\theta\mid y)\big)$. The left side is fixed, so raising the first term lowers the divergence (derivation 12). EM is the special case with a point estimate for one block and the exact conditional for the other.
- **Why EP is feasible.** Each likelihood factor depends on the parameters only through one linear predictor, so the moment matching is a one-dimensional integral.
- **Likelihood-free (ABC).** Draw parameters from the prior, simulate data, keep the parameters whose simulated data are close to the real data on chosen summaries. Needs only a simulator; costs are the choice of summaries, the tolerance and a low acceptance rate.
- **Check.** An approximate posterior is still a distribution you can simulate from, so compare it with exact simulation on a small case and run predictive checks.

### 52. Laplace's method for an integral
- **Formula.** $\int h(\theta)\,p(\theta\mid y)\,d\theta\approx h(\theta_0)\,p(\theta_0\mid y)\,(2\pi)^{d/2}\,\big|{-u''(\theta_0)}\big|^{-1/2}$, with $u=\log(h\,p)$ maximised at $\theta_0$.
- **In words.** Near its peak the integrand looks like a normal curve; a normal curve's area is known.

### 53. Checking a computation with fake data
- **Recipe.** Choose parameter values; simulate data from the model; fit; see whether the known values are recovered (half of the 50% intervals should contain them). If not, the program or the model is wrong.
- **When lost, simplify.** Remove a parameter; put it back fixed at zero to confirm nothing changes; fix it at a plausible value; give it a tight prior; finally free it. Compare each stage with the previous one, and compare two different algorithms on the same model.
- **Typical bugs.** A variance passed where a standard deviation was expected; a term missing from the log posterior; a parameter and its reciprocal confused; miscoded missing values showing up as absurd predictions.

---

## I. Regression and beyond

### 54. Linear regression
- **Big picture.** A model for $y$ given $x$. Classical least squares is the Bayesian answer under a flat prior on $(\beta,\log\sigma)$.
- **Formula.** $\beta\mid\sigma^2,y\sim\mathrm N\big(\hat\beta,\ V_\beta\sigma^2\big)$ with $\hat\beta=(X^TX)^{-1}X^Ty$, $V_\beta=(X^TX)^{-1}$; $\sigma^2\mid y\sim\text{Inv-}\chi^2(n-k,s^2)$, $s^2=\frac1{n-k}(y-X\hat\beta)^T(y-X\hat\beta)$.
- **In words.** Topic 19 with a line in place of a mean: same factorisation, same two-step simulation.
- **Keep apart.** Describing how $y$ varies with $x$; predicting $y$ for new $x$; saying what would happen if $x$ were changed (causal). The third needs the design assumptions of topic 38.
- **When assumptions fail.** Try in this order: add or transform predictors; transform the outcome; then model unequal variances or correlated errors. With a known error covariance $\Sigma_y$, multiply $y$ and $X$ by $\Sigma_y^{-1/2}$ and the problem is ordinary regression again. Ignoring correlation between observations makes the answer look more precise than it is.
- **Why the distribution of $x$ is ignored.** If the parameters of $p(x)$ and of $p(y\mid x)$ are independent a priori, the posterior factorises and nothing is lost by modelling $y\mid x$ alone.
- **Proper posterior.** Needs more observations than coefficients and no column of $X$ that is a combination of the others.
- **Prediction.** Given $\sigma$: $\tilde y\sim\mathrm N\big(\tilde X\hat\beta,\ \sigma^2(I+\tilde XV_\beta\tilde X^T)\big)$: noise plus coefficient uncertainty; averaging over $\sigma$ gives a $t$ with $n-k$ degrees of freedom.
- **A group with no data.** Its coefficient is informed only by the prior; with a flat prior the predictive variance is infinite, which shows plainly that extrapolation rests on assumptions.

### 55. Priors in regression: regularisation
- **Trick.** A normal prior $\beta_j\sim\mathrm N(\beta_{j0},\sigma_{\beta_j}^2)$ is one extra data row: outcome $\beta_{j0}$, a 1 in column $j$, variance $\sigma_{\beta_j}^2$. Check by extremes: infinite prior variance does nothing; zero fixes the coefficient.
- **In words.** Ridge is a normal prior; the lasso is the mode under a double-exponential prior; dropping a variable is a prior with a spike at zero. Shrinkage priors peaked at zero with long tails say "probably small, possibly large". Put predictors on a common scale first so one prior suits all coefficients.
- **Collinearity.** The data inform only some combinations of coefficients; the fix is more data or prior information.
- **Three choices in any regularisation.** The scale of the prior (how much); its shape (a normal shrinks every estimate by the same proportion, a double-exponential by the same amount, a long-tailed prior shrinks small estimates strongly and large ones little); and the summary reported (a mode looks more regularised than the full posterior).
- **Why the lasso gives exact zeros.** A sharp peak at zero in the prior together with reporting the mode. The posterior draws themselves are never exactly zero.
- **Prior information on $\sigma^2$.** Inv-$\chi^2(n_0,\sigma_0^2)$ acts as $n_0$ extra observations with variance $\sigma_0^2$.
- **Inequality constraints.** Simulate without them and discard the draws that violate them; if most are discarded, the data disagree with the constraint.
- **Selection.** With $H$ candidates there are $2^H$ models and usually many near-ties: average over them, or keep the terms with inclusion probability above one half, not the single most probable model.

### 56. Hierarchical regression; varying intercepts and slopes; Anova
- **In words.** Give each group its own coefficient, then model the batch of group coefficients with a common distribution whose spread is estimated. *Eight schools* is the simplest case.
- **Words.** Prefer "varying coefficients" to "fixed and random effects"; in a Bayesian model every unknown has a distribution.
- **Anova reread.** Each row of an Anova table is a batch of coefficients with its own standard deviation; the analysis is about those standard deviations.
- **Varying slopes too.** Needs a covariance matrix for the group-level pair; use the scaled inverse-Wishart or separate scales and a correlation.
- **Same thing as correlation.** Averaging over group intercepts makes units of one group correlated: $\rho=\sigma_\beta^2/(\sigma^2+\sigma_\beta^2)$.
- **Two standard deviations per batch.** Superpopulation $\sigma_m$: what a new coefficient of this kind might be. Finite-population $s_m$: spread of the coefficients actually present. With two well-measured levels $s_m$ is known well and $\sigma_m$ hardly at all. Whether effects are called fixed or random does not change the inference, only which of the two you use.
- **Predicting a new group or year.** Its coefficient is not among the estimated ones; draw it from $\mathrm N(0,\tau^2)$ with each posterior draw of $\tau$.
- **Why the plain regression failed** (*election forecasting*): errors shared within a year make state results move together, so national forecasts were far too confident.

### 57. Generalised linear models
- **Three parts.** A linear predictor $X\beta$; a link $g$ with $g(\mathrm E\,y)=X\beta$; a data distribution. Normal with identity, binomial with logit or probit, Poisson with log.
- **In words.** Everything already learned (priors, pooling, simulation, checks) carries over; only the likelihood changed.
- **Reading coefficients.** They act on the link scale, so the change in probability depends on where you start. Translate by comparing a reference case before and after.
- **Latent-variable view.** Probit: a hidden normal variable above or below zero. Ordered categories: several cut-points. Offset: a term with coefficient fixed at 1 (log exposure).
- **Separation.** A predictor that perfectly splits the outcomes sends the estimate to infinity. A weakly informative prior ($t$ or Cauchy centred at zero) gives a finite, sensible answer.
- **Overdispersion.** Counts vary more than Poisson allows: add an observation-level error or use the negative binomial.
- **Fitting by repeated least squares.** At the current $\hat\beta$ replace each observation by a pseudo-observation $z_i=\hat\eta_i-L_i'/L_i''$ with variance $-1/L_i''$ ($L_i$ the log-likelihood of point $i$ as a function of $\eta_i$) and run weighted least squares; repeat. Logistic case: $z_i=\hat\eta_i+\dfrac{y_i-n_i\hat p_i}{n_i\hat p_i(1-\hat p_i)}$, variance $\dfrac1{n_i\hat p_i(1-\hat p_i)}$. This is Newton's method, and a normal prior just adds rows (derivation 11).
- **A default prior.** Centre each input; scale binary inputs to differ by 1 and continuous ones to standard deviation 0.5; give coefficients independent Cauchy priors with scale 2.5 and the intercept scale 10. Reason: a change of 5 on the logit scale takes a probability from 0.01 to 0.5, more than almost any real effect. Say that this is a default that leaves real knowledge out, not a statement of belief.
- **Overdispersed counts with a baseline.** $y_i\sim\mathrm{Poisson}\big(n_i\,e^{X_i\beta+\epsilon_i}\big)$, $\epsilon_i\sim\mathrm N(0,\sigma^2)$: $n_i$ is the offset, $\epsilon_i$ absorbs extra variation, $e^{\beta}$ are rate ratios.
- **When a linear model is still fine.** A bounded outcome whose values stay well inside the bounds (proportions between 0.2 and 0.8) can be modelled on the raw scale for easier interpretation.

### 58. More than two categories; tables of counts
- **Unordered categories.** $\log\dfrac{\Pr(\text{category }j)}{\Pr(\text{baseline})}=X\beta^{(j)}$, one coefficient vector per category, zero for the baseline.
- **Ordered categories.** One coefficient vector and several cut-points on a latent scale; the response is the interval the latent value falls in.
- **Poisson trick.** Independent Poisson counts, given their total, are multinomial; so multinomial models can be fitted as Poisson regressions with a nuisance term per total.
- **Tables.** A loglinear model writes the log of each expected cell count as main effects plus interactions. An interaction left out is an independence (or conditional independence) assumed.

### 59. Robust models
- **Question.** How much does the answer depend on a few extreme points or on an assumption that cannot be checked?
- **Thought experiment.** In *eight schools*, change one estimate to 100: the normal model concludes the groups vary wildly and stops pooling everyone.
- **Fix.** Long-tailed distributions. $t_\nu$ in place of the normal ($\nu=1$ Cauchy, $\nu\to\infty$ normal).
- **Trick.** $t$ is a normal whose variance is itself random: $y_i\mid V_i\sim\mathrm N(\mu,V_i)$, $V_i\sim\text{Inv-}\chi^2(\nu,\sigma^2)$. An outlier is explained as a point with a large $V_i$, which automatically gives it less weight.
- **Why not always robust.** Each standard model has a reason: binomial for independent identical trials, Poisson for events at a steady rate, normal for sums and averages. Where that reason holds (an estimate that is an average of many students) use it; where the choice was convenience, check and compare with a wider family.
- **Weights.** Fitting a $t$ regression is least squares with weight $\dfrac{\nu+1}{\nu\sigma^2+r_i^2}$ for a point with residual $r_i$, recomputed until stable.
- **Scanning.** Refit for several $\nu$ and plot summaries against $1/\nu$ from 0 (normal) to 1 (Cauchy).
- **Binary outcomes.** A latent $t$ in place of the logistic or normal lets an occasional stray point be mispredicted without bending the whole fit; $\nu$ must be fixed because binary data cannot estimate it.

### 60. Missing data
- **In words.** A missing value is one more unknown, treated like a parameter: it has a posterior. Alternate between imputing the missing values given the parameters and updating the parameters given the completed data.
- **Multiple imputation.** Several completed datasets, analysed separately and combined, carry the uncertainty; a single fill-in hides it.
- **Trap.** Dropping incomplete cases, or treating "don't know" as "no", are both models, usually bad ones.
- **Workflow.** Build one model for everything; keep a handful of completed datasets; analyse each as if complete; combine. With simulations, pool the draws. With estimates and variances: average the estimates; total variance = average within-imputation variance $+\ (1+\tfrac1K)\times$ variance between the $K$ estimates.
- **Three bounds first.** Before modelling, compute what the naive options give (drop incomplete cases; count missing as "no"); they bracket the answer and show what is at stake (*plebiscite poll*).
- **EM detail.** The E-step fills in expected sufficient statistics, so squares and products of missing values need their conditional variances and covariances, not just filled-in means.
- **Check.** Plot imputed and observed values together; imputations that look systematically different reveal a missing predictor in the imputation model.

### 61. Nonlinear models
- **In words.** When the science gives a curve (a dose-response, a differential equation), fit that curve. Parameters with physical meaning can take informative priors from earlier work, and often must, because the data alone cannot separate them. Individuals are tied together hierarchically.
- **Build in stages, one sentence each.** Expected response as a curve of the input; measurement error (often growing with the level); other error sources; priors. Then show the fitted curve with the data.
- **Two kinds of spread.** For each population parameter keep apart how uncertain the average is and how much individuals differ. A quantity can be poorly known on average (a factor of 100) yet similar across people (a factor of 4), or the reverse.
- **Uses of the fitted model.** Predictions under conditions never observed, for the individuals studied and for a new individual (draw parameters from the population distribution). Validate on outside data and say where it fails.

### 62. Basis functions and splines
- **In words.** An unknown smooth curve written as a weighted sum of fixed bumps: $\mu(x)=\sum_h\beta_hb_h(x)$. That is linear regression in the weights. Too many bumps overfit, so shrink the weights or let a prior switch some off.
- **Resolution.** The width of the bumps sets the finest feature that can be fitted.
- **Prior matters.** Independent zero-centred priors on many weights pull the curve toward zero. Centre the prior on a simple fit (a line) or tie neighbouring weights together.
- **Many predictors.** Data become sparse quickly. Use sums of one-predictor curves, add interactions sparingly, and build in what is known about shape: a dose-response curve that cannot decrease is a prior constraint and sharpens the answer.

### 63. Gaussian processes
- **In words.** A prior on whole functions. Any finite set of function values is jointly normal; the mean function is the initial guess; the covariance function says how alike nearby values are.
- **Formula.** $k(x,x')=\tau^2\exp\!\big(-\tfrac{|x-x'|^2}{2l^2}\big)$: $\tau$ sets how big the wiggles are, $l$ how quickly they change.
- **Start with.** Pictures of random curves drawn from the prior for a few $(\tau,l)$. Then data pin the curves down near observed points.
- **Building.** Add processes with different scales for trend, season and weekday (*birthdays*).
- **Formula at a new point.** With $K$ the covariance among observed inputs, $K_*$ between new and observed, $K_{**}$ among new: mean $K_*(K+\sigma^2I)^{-1}y$, covariance $K_{**}-K_*(K+\sigma^2I)^{-1}K_*^T$ (derivation 13).
- **Link to basis functions.** Normal priors on basis weights are a Gaussian process with covariance $b(x)^T\Sigma\,b(x')$. Sums and products of covariance functions are covariance functions, which is how trend, period and decay are combined.
- **Practicalities.** One length-scale per predictor (a very long one switches the predictor off). Cost grows as $n^3$. For non-normal data put the process on a latent function and use a link.
- **Models grow.** The *birthdays* analysis was done twice: the first model's hand-picked special days and autocorrelated residuals led to a second with an effect for every day of the year.

### 64. Finite mixtures
- **In words.** The data come from several sub-populations and the labels are missing. Give each observation a hidden label $z_i$; given the labels the model is simple, and given the parameters the labels are easy to draw.
- **Rule.** If you can observe the label, use it and avoid a mixture.
- **Trap.** Label switching: the component names are arbitrary, so "component 1" has no fixed meaning unless an ordering or a prior pins it. The likelihood is unbounded when a component collapses onto one point.
- **Unifying remark.** Hierarchical models, the $t$, the negative binomial and the beta-binomial are mixtures over a continuous hidden quantity.
- **Two uses, keep them apart.** As a flexible building block for an unknown density or population distribution: safe. As a way to discover real groups: fragile, because the clusters depend entirely on the assumed shape of a component; a skewed group needs two normal components, so the number of components is not the number of groups.
- **E-step and Gibbs step for a label.** Probability of component $h$ for observation $i$ is $\dfrac{\lambda_h f_h(y_i)}{\sum_k\lambda_kf_k(y_i)}$: Bayes' rule. EM uses it as a fractional membership; Gibbs draws the label from it.
- **What to monitor.** Quantities that do not depend on labels (the fitted density, predictions).
- **Unknown number of components.** Fit a generous upper bound $H$ with Dirichlet$(1/H,\dots,1/H)$ weights; unneeded components stay nearly empty. Use priors that place components near the data; very diffuse ones distort the result.

### 65. Dirichlet process models
- **Ladder.** A histogram with a Dirichlet prior on the bin probabilities. Then ask: can we avoid choosing bins? The Dirichlet process is that prior for every possible set of bins at once, with a base guess $P_0$ and a concentration $\alpha$ that acts as a prior sample size. Its draws are discrete, so it is used as the mixing distribution of a mixture.
- **Story.** Customers enter a restaurant. Customer $i$ joins an occupied table with probability proportional to the number already there, $n_c/(i-1+\alpha)$, or starts a new table with probability $\alpha/(i-1+\alpha)$. Tables are clusters; their number grows slowly with the sample.
- **In words.** A mixture model that does not fix the number of components in advance.
- **Same weighted average again.** Given data, the estimated distribution is $\dfrac{\alpha}{\alpha+n}P_0+\dfrac n{\alpha+n}\times$(empirical distribution): prior guess and data, weights $\alpha$ and $n$.
- **Stick-breaking picture.** Break a fraction Beta$(1,\alpha)$ off a unit stick: the weight of the first value, itself drawn from $P_0$. Break the same kind of fraction off what remains, and continue. Small $\alpha$: a few big pieces. Large $\alpha$: many small ones.
- **Traps.** A very diffuse $P_0$ is not neutral: it makes new clusters improbable and collapses everything into one, and results then depend on the units of measurement; standardise first. "Nonparametric" still has assumptions: a mixture of Poissons cannot fit counts whose variance is below their mean.
- **Across groups.** Sharing values with group-specific weights lets clusters be shared between groups (hierarchical version); clustering whole groups with identical distributions is the nested version.

