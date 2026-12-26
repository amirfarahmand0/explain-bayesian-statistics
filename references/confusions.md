# Common confusions and how to clear them

Each entry: what the learner says or thinks, why it happens, and the shortest fix. When a learner says "I don't understand" without saying where, the cause is usually one of the first ten.

## Contents

1. Basic objects
2. Priors
3. Prediction
4. Several parameters and hierarchical models
5. Intervals, tests and classical methods
6. Model checking and comparison
7. Computation
8. Regression and later models
9. Data collection and decisions
10. When the explanation itself is the problem

---

## 1. Basic objects

**"Is the likelihood a distribution for $\theta$?"**
No. $p(y\mid\theta)$ is a distribution over $y$ for each fixed $\theta$. Read as a function of $\theta$ with $y$ fixed it is the likelihood, and it need not integrate to one. Multiplying by the prior and normalising is what turns it into a distribution over $\theta$.

**"Why can we throw away $p(y)$?"**
It does not contain $\theta$. It only rescales the curve so the area is one. The shape in $\theta$ is all that identifies the posterior, and once the shape is recognised the constant is known.

**"Where did the binomial coefficient (or $1/y!$, or $1/\sqrt{2\pi}$) go?"**
Same answer: no $\theta$ in it. Show the line before and the line after, with the dropped factor named.

**"$p$ means too many things."**
One symbol for every density is deliberate: the arguments say which one. $p(\theta)$ prior, $p(y\mid\theta)$ data model, $p(\theta\mid y)$ posterior. If it still troubles the learner, name each in words every time for a while.

**"Is $\theta$ random? It has a true value."**
It has a fixed unknown value. The distribution describes our uncertainty about it, not physical randomness. Both readings ("random" and "fixed but unknown") lead to the same calculations.

**"Why is the $n$-trial likelihood $\theta^y(1-\theta)^{n-y}$ and not something with a binomial coefficient?"**
A particular sequence has probability $\theta^y(1-\theta)^{n-y}$; the count has that times the number of sequences. The extra factor has no $\theta$, so for inference about $\theta$ they are the same. For two future trials both being successes the probability given $\theta$ is $\theta^2$; for exactly one success in two it is $2\theta(1-\theta)$.

**"Exchangeable means independent?"**
No. Exchangeable units are independent *given* $\theta$, but $\theta$ is unknown, so seeing some of them changes what you expect of the others. That dependence is the whole point of learning from data.

## 2. Priors

**"The prior is subjective, so the answer is arbitrary."**
The data model is just as much a choice. A prior can come from earlier data, from a hierarchical model fitted to the present data, or be made deliberately weak. And the choice can be tested: refit with another reasonable prior and see whether the conclusion moves. With enough data it does not.

**"A flat prior means no information."**
Flat on what scale? Flat on $\theta$ is not flat on $\log\theta$ or $\theta^2$. A flat prior is one convenient choice, and it can be quite informative on another scale (a uniform prior on a probability says a rare event is as likely to have probability 0.9 as 0.001).

**"An improper prior is illegal."**
It is a shortcut for a very wide proper prior. It is usable if, and only if, the posterior it gives is proper. That has to be checked, and it sometimes fails (flat on $\log\tau$ for a group-level standard deviation).

**"Conjugate priors are the correct priors."**
They are the convenient ones: closed-form posterior, readable as pseudo-data. Any other prior is allowed; it just needs a grid or simulation.

**"What do $\alpha$ and $\beta$ mean?"**
Pseudo-data. Beta$(\alpha,\beta)$: $\alpha-1$ successes and $\beta-1$ failures seen before. Then ask whether that much imaginary data is reasonable.

**"Inverse-gamma(0.001, 0.001) is the standard noninformative prior for a variance."**
For a group-level variance it is not noninformative: where the data cannot rule out small values, the posterior follows the prior, and the answer changes with the 0.001. Use a uniform or half-Cauchy on the standard deviation.

**"A hyperparameter is a kind of tuning constant."**
It is a parameter of the distribution of other parameters. In a hierarchical model it is unknown and estimated from the data like anything else.

## 3. Prediction

**"Why not just plug the best $\theta$ into the data model?"**
That ignores uncertainty about $\theta$ and gives predictions that are too confident. The predictive distribution averages over the posterior; its variance is data noise plus parameter uncertainty.

**"Posterior versus posterior predictive."**
Posterior: about the unknown $\theta$, which will never be observed. Predictive: about a future observation $\tilde y$, which could be. As $n$ grows the posterior shrinks to a point; the predictive does not, because new data stay noisy.

**"Do I have to do that integral every time?"**
No. Conjugate models have named predictive distributions (beta-binomial, negative binomial, normal, $t$). Otherwise simulate: draw $\theta$, then $\tilde y$.

**"Prior predictive versus marginal likelihood."**
The same object, $p(y)=\int p(\theta)p(y\mid\theta)\,d\theta$, under two names: a distribution over data you might see, or, evaluated at the data you did see, the constant in Bayes' rule and the ingredient of a Bayes factor.

**"New data from the same group or from a new group?"**
In a hierarchical model these differ. A new group needs a new $\theta$ drawn from the population distribution first, so its prediction is wider.

## 4. Several parameters and hierarchical models

**"How do we get rid of the parameter we don't care about?"**
Average over it. With draws from the joint posterior this means: ignore its column.

**"Why does a $t$ distribution appear?"**
A normal with an uncertain variance, averaged over that uncertainty, has heavier tails than a normal. That average is the $t$.

**"Isn't it circular to estimate the prior from the data?"**
It would be if the estimated prior were then treated as known. The hierarchical model avoids this: the population distribution has unknown parameters with their own prior, and everything is inferred jointly. The data inform the population distribution, and the population distribution informs each group.

**"Shrinkage biases the estimates."**
Toward the group mean, yes, and that is why they are better on average: a raw extreme is partly noise. The amount of pull depends on how noisy the group's own data are and on how much the groups really differ, which is learned from the data.

**"The best estimate of $\tau$ is zero, so the groups are identical."**
A mode at zero means zero is the single most likely value, not that other values are ruled out. The posterior may give most of its mass to positive values. Average over $\tau$.

**"More parameters than data points cannot work."**
It works when the parameters are tied together by a population distribution. They are not free, and the effective number of parameters is smaller than the count.

**"Fixed effects and random effects."**
The terms are used inconsistently across fields. Say instead whether a coefficient is modelled as one of a batch with a common distribution (and so partially pooled) or not.

## 5. Intervals, tests and classical methods

**"A 95% confidence interval contains the parameter with probability 95%."**
That is the reading of a posterior interval. The confidence statement is about the procedure across repeated datasets. In simple problems with vague priors the two intervals coincide numerically, which is why the confusion persists.

**"Central interval or highest-density interval?"**
Central (equal tails) is the default: simple from draws and unchanged by transforming the parameter. Highest-density is the shortest region; it matters for skewed or two-humped posteriors.

**"Is the effect significant?"**
Reframe: what is the posterior for the effect, and what is the probability it exceeds a size that matters? An exact-zero hypothesis for a continuous quantity is rarely the real question.

**"The posterior mean is biased."**
Bias is a property across repeated data given a fixed true value. The posterior mean trades a little bias for less variance, and conditions on the data you actually have.

**"Bayes and maximum likelihood give different answers, so one is wrong."**
Maximum likelihood is the posterior mode under a flat prior. With much data the two agree. With little data they differ because the prior carries information and because a mode is not a mean.

## 6. Model checking and comparison

**"The posterior predictive $p$-value is the probability the model is true."**
It is the probability, under the fitted model, that replicated data would show a more extreme value of the test quantity than the real data did. Values near 0 or 1 say the model does not reproduce that feature.

**"The check passed, so the model is right."**
It passed for that feature. Another feature may fail. And a statistic the model is fitted to passes automatically.

**"Checking uses the data twice."**
Yes, and it is still useful: the aim is to find features the model cannot reproduce, not to compute a calibrated error rate. Cross-validation is the version that avoids reuse.

**"Lower WAIC means the true model."**
It means better estimated predictive accuracy for new data, with uncertainty. Differences should be large relative to their noise before they are taken seriously, and prediction is not the only reason to prefer a model.

**"What is the effective number of parameters?"**
A measure of how much the model adapted to the data. A coefficient heavily shrunk by its prior counts as a fraction of a parameter.

**"Bayes factor of 10: strong evidence."**
Only relative to the two priors used. Widen the prior of one model and its marginal likelihood drops, changing the factor, with the data and the fit unchanged.

**"The model that fits the data better gives the better answer."**
Not for a question the data say little about. Fit is judged where the data are; a total or an extreme quantile depends on the tail, where they are not. Check the quantity you care about and add what is known about it.

**"BIC is the Bayesian criterion."**
It approximates a marginal likelihood (how probable the data are under a model, averaged over its prior). WAIC and cross-validation estimate predictive accuracy. Different goals, sometimes different rankings.

**"WAIC and leave-one-out are the same."**
Close in simple models. Leave-one-out predicts each point without using it; they separate in hierarchical models, and what you leave out (one observation or one whole group) changes what "new data" means.

**"The check failed, so the model is useless."**
It is wrong for that feature. Whether that matters depends on what the model is used for. Say which uses are safe and which are not.

## 7. Computation

**"MCMC draws are a sample from the posterior."**
Only after the chain has reached the posterior, and they are correlated. Hence warm-up, several chains, $\hat R$ and effective sample size.

**"Why does Metropolis work with an unnormalised density?"**
It uses only the ratio of the density at two points, and the constant cancels.

**"A rejected proposal is thrown away."**
No: the chain stays where it is and that value is recorded again. Dropping the repeats would bias the result.

**"Warm-up draws are wasted."**
They are the price of forgetting the starting point; in Stan they are also when the sampler tunes itself.

**"Gibbs versus Metropolis."**
Gibbs draws each parameter exactly from its conditional distribution, so nothing is rejected; it needs those conditionals to be known distributions. Metropolis needs only the ability to evaluate the density, and pays with rejections.

**"$\hat R=1$, so it converged."**
It means the chains agree with each other. Chains can agree while all missing a second mode. Use spread-out starts and look at the traces.

**"More draws fix a bad model."**
More draws reduce simulation error, which is usually small already. They do nothing for a wrong model or weak data.

**"Variational inference gives the posterior."**
It gives the closest member of a simple family, usually with too little spread and no correlation between parameters. Good for a quick look or a large problem; check against simulation where possible.

**"The mode is the Bayesian estimate."**
A mode is one summary, and a poor one for skewed posteriors or modes at a boundary. The posterior is the answer; summarise it with intervals.

**"The interval changed when I ran it again, so something is broken."**
Simulation has its own small error. The mean barely moves; an extreme quantile moves more because few draws fall near it. Compare the change with the posterior standard deviation, and report fewer digits.

**"`se_mean` is the uncertainty about the parameter."**
It is the simulation error of the reported mean and shrinks as more draws are taken. The posterior standard deviation is the uncertainty about the parameter and does not.

**"More parameters always make sampling slower."**
A redundant parameter can break a dependence that traps the sampler (parameter expansion; hidden variances in a $t$ model). The price is that the added parameters mean nothing by themselves.

**"Maximise over everything at once."**
In a hierarchical model the joint mode of group effects and their variance sits at a variance near zero even when the data say otherwise. Maximise the marginal posterior of the hyperparameters, or better, simulate.

## 8. Regression and later models

**"The coefficient in a logistic regression is the change in probability."**
It is the change in log odds. The change in probability depends on the starting point; at most it is a quarter of the coefficient (near 50%).

**"A prior on coefficients is cheating."**
Ridge and lasso penalties are priors under another name, and dropping a variable is a prior that puts all its mass on zero. Stating the prior makes the assumption visible.

**"The model would not converge because of separation."**
A predictor that perfectly divides the outcomes pushes the estimate to infinity. A weakly informative prior centred at zero solves it.

**"A $t$ model deletes outliers."**
It keeps every point but lets a point that is far away be explained by a large variance of its own, which reduces its pull.

**"Missing values should be filled with the mean."**
That hides uncertainty and distorts relationships. Treat them as unknowns with a distribution and impute several times.

**"A Gaussian process is a model of Gaussian data."**
It is a prior on a function: any set of the function's values is jointly normal. The data model on top can be anything.

**"Which component is component 1?"**
In a mixture the labels are arbitrary unless something orders them. Summaries of "component 1" across MCMC draws can be meaningless.

**"The Bayesian lasso gives coefficients that are exactly zero."**
Only its mode does. The posterior draws under a double-exponential prior are never exactly zero. Exact zeros come from reporting a mode, or from a prior with a real lump of probability at zero.

**"Fixed effects or random effects?"**
One model: a batch of coefficients with a common distribution. The question hides a different one: do you want to talk about these particular groups (use the spread of the coefficients present) or about new groups (use the population standard deviation)?

**"Nonparametric means no assumptions."**
It means many parameters and a prior that controls them. The building blocks still limit what can be fitted, and the base distribution and concentration matter.

**"The clusters found by a mixture are real groups."**
They are components of an assumed shape. One skewed group needs two normal components. Treat clusters as a description unless something outside the model confirms them.

**"A very vague prior is the safe choice when the number of components is unknown."**
It penalises extra components heavily, for the same reason that vague priors distort Bayes factors, and the result then depends on the units of measurement. Put the data on a standard scale and use a prior of about that size.

## 9. Data collection and decisions

**"The posterior depends only on the likelihood, so how the data were collected is irrelevant."**
True for a stopping rule that depends only on data already seen. False when which values are observed depends on things not in the model: then the collection process has its own likelihood term.

**"Randomisation is a frequentist idea."**
It makes the Bayesian answer insensitive to the model for who got which treatment, and lets that model be left out. Without it the same analysis needs assumptions that cannot be checked.

**"Adjust for everything measured."**
Not for a variable the treatment itself changes. Conditioning on it removes part of the effect being estimated.

**"The effect of being offered the treatment is the effect of the treatment."**
They differ when some people do not comply. The first is estimated directly; the second needs an assumption about those who would not comply, and then equals the first divided by the proportion who comply.

**"The effect is not significant, so leave it out of the decision."**
A decision uses the whole posterior. An uncertain effect with a large possible benefit can still change the best action.

**"More information is always worth getting."**
Only if some possible result would change what you do, and by more than the information costs.

## 10. When the explanation itself is the problem

Signs, and what to do:

| Sign | Likely cause | Do |
|---|---|---|
| "Too complicated", "too much" | Several ideas in one message | Cut to the one idea asked about; one step per message |
| "Why?" about one line | A step was skipped or a trick not named | Redo that line in two smaller lines; name the trick |
| "I don't see where this comes from" | General formula with no example | Go down one rung of the ladder; use numbers |
| "What is that distribution?" | Introduced without a card | Give the card (story, support, mean and variance, why here) |
| "Can you show me?" | A spatial idea told in words | Draw it; if possible with a slider for the quantity that matters |
| The same question again | The explanation was repeated, not changed | Change the example or the angle; state the result as a contrast of two extremes |
| "So what is the answer?" | No statement in terms of the original question | Give the number and the sentence it supports |
| Silence after a long derivation | Lost early | Ask nothing; restart shorter from the model statement |
