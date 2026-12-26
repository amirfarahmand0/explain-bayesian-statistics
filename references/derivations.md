# Core derivations, laid out step by step

These are models of how to present hard algebra so that it can be followed and redone: **Goal**, **Start**, **Plan**, numbered **Steps** each with what was done and why, **Result**, **In words**, **Check**. Use the same form for any other derivation. The algebra here has been checked; reuse it.

## Contents

1. Posterior for a proportion (beta and binomial)
2. Posterior for a normal mean (completing the square)
3. From one observation to $n$
4. The predictive distribution, two ways
5. Marginal and predictive by division (the negative binomial)
6. Normal data, mean and variance unknown (why the $t$ appears)
7. The hierarchical normal model
8. The normal approximation to a posterior
9. Why the Metropolis rule gives the right distribution
10. Why EM goes uphill
11. A Newton step is a weighted regression (and the prior is extra rows)
12. The variational lower bound
13. Prediction from a Gaussian process
14. Why the posterior concentrates on the right value

---

## 1. Posterior for a proportion

**Goal.** Find $p(\theta\mid y)$: what we believe about a success probability $\theta$ after seeing $y$ successes in $n$ trials.

**Start.** Data model $y\mid\theta\sim\mathrm{Bin}(n,\theta)$, so $p(y\mid\theta)=\binom ny\theta^y(1-\theta)^{n-y}$. Prior $\theta\sim\mathrm{Beta}(\alpha,\beta)$, so $p(\theta)=c\,\theta^{\alpha-1}(1-\theta)^{\beta-1}$ where $c$ is a constant.

**Plan.** Multiply prior by likelihood, keep only what depends on $\theta$, and recognise the shape.

**Steps.**

1. *Bayes' rule.* $p(\theta\mid y)\propto p(\theta)\,p(y\mid\theta)$.
 Why: the denominator $p(y)$ has no $\theta$ in it; it only rescales.
2. *Substitute.* $p(\theta\mid y)\propto c\,\theta^{\alpha-1}(1-\theta)^{\beta-1}\times\binom ny\theta^y(1-\theta)^{n-y}$.
3. *Drop factors without $\theta$.* $c$ and $\binom ny$ are numbers once $y$ is observed. So $p(\theta\mid y)\propto\theta^{\alpha-1}(1-\theta)^{\beta-1}\,\theta^y(1-\theta)^{n-y}$.
 Why allowed: we are describing a curve in $\theta$; multiplying it by a number does not change its shape, and the total area will be fixed at one at the end.
4. *Add exponents.* $p(\theta\mid y)\propto\theta^{\alpha+y-1}(1-\theta)^{\beta+n-y-1}$.
5. *Recognise.* A curve proportional to $\theta^{a-1}(1-\theta)^{b-1}$ on $(0,1)$ is a Beta$(a,b)$. Here $a=\alpha+y$, $b=\beta+n-y$.

**Result.** $\theta\mid y\sim\mathrm{Beta}(\alpha+y,\ \beta+n-y)$.

**In words.** Add the successes to the first parameter and the failures to the second. The prior behaves like earlier data.

**Check.** Mean $=\dfrac{\alpha+y}{\alpha+\beta+n}=\dfrac{\alpha+\beta}{\alpha+\beta+n}\cdot\dfrac{\alpha}{\alpha+\beta}+\dfrac{n}{\alpha+\beta+n}\cdot\dfrac yn$: a weighted average of prior mean and sample proportion. $n=0$ gives the prior mean; $n\to\infty$ gives $y/n$.

---

## 2. Posterior for a normal mean (one observation)

**Goal.** Find $p(\theta\mid y)$ when $y\mid\theta\sim\mathrm N(\theta,\sigma^2)$ with $\sigma^2$ known and prior $\theta\sim\mathrm N(\mu_0,\tau_0^2)$.

**Plan.** Multiply the two normal curves. The exponent will be a quadratic in $\theta$. A density whose log is a quadratic in $\theta$ is normal, so we only need to read off its mean and variance. Reading them off is "completing the square".

**Steps.**

1. *Bayes' rule with constants dropped.*
 $$p(\theta\mid y)\propto\exp\!\Big(-\frac{(\theta-\mu_0)^2}{2\tau_0^2}\Big)\exp\!\Big(-\frac{(y-\theta)^2}{2\sigma^2}\Big).$$
 Why: the factors $1/\sqrt{2\pi\tau_0^2}$ and $1/\sqrt{2\pi\sigma^2}$ contain no $\theta$.
2. *Combine the exponents.* $p(\theta\mid y)\propto\exp\!\Big(-\frac12\Big[\frac{(\theta-\mu_0)^2}{\tau_0^2}+\frac{(y-\theta)^2}{\sigma^2}\Big]\Big)$.
3. *Expand both squares.* The bracket is
 $$\frac{\theta^2-2\mu_0\theta+\mu_0^2}{\tau_0^2}+\frac{\theta^2-2y\theta+y^2}{\sigma^2}.$$
4. *Collect by powers of $\theta$.*
 $$\theta^2\Big(\frac1{\tau_0^2}+\frac1{\sigma^2}\Big)-2\theta\Big(\frac{\mu_0}{\tau_0^2}+\frac y{\sigma^2}\Big)+\Big(\frac{\mu_0^2}{\tau_0^2}+\frac{y^2}{\sigma^2}\Big).$$
 Why: the first two groups control the shape in $\theta$; the last has no $\theta$.
5. *Drop the last group.* It is a constant inside an exponential, so a constant factor outside. Call $a=\dfrac1{\tau_0^2}+\dfrac1{\sigma^2}$ and $b=\dfrac{\mu_0}{\tau_0^2}+\dfrac y{\sigma^2}$. Then $p(\theta\mid y)\propto\exp\!\big(-\tfrac12a\theta^2+b\theta\big)$.
6. *Compare with a normal.* A $\mathrm N(m,v)$ density is $\propto\exp\!\big(-\frac{(\theta-m)^2}{2v}\big)=\exp\!\big(-\frac1{2v}\theta^2+\frac mv\theta+\text{const}\big)$. Matching coefficients: $\dfrac1v=a$ and $\dfrac mv=b$, so $v=1/a$ and $m=b/a$.

**Result.**
$$\theta\mid y\sim\mathrm N(\mu_1,\tau_1^2),\qquad\frac1{\tau_1^2}=\frac1{\tau_0^2}+\frac1{\sigma^2},\qquad\mu_1=\frac{\mu_0/\tau_0^2+y/\sigma^2}{1/\tau_0^2+1/\sigma^2}.$$

**In words.** Call one over a variance the precision. Posterior precision is prior precision plus data precision. The posterior mean is the average of prior mean and observation, each weighted by its precision.

**Check.** $\tau_0^2\to\infty$ (no prior information): $\mu_1\to y$, $\tau_1^2\to\sigma^2$. $\tau_0^2\to0$ (prior certain): $\mu_1\to\mu_0$. $y=\mu_0$: the mean does not move but the variance still shrinks.

**Shortcut to remember.** For any exponent of the form $-\tfrac12a\theta^2+b\theta$: the distribution is $\mathrm N(b/a,\ 1/a)$. After doing steps 3 to 6 once, use this directly.

---

## 3. From one observation to $n$

**Goal.** The same posterior with $y_1,\dots,y_n$ independent $\mathrm N(\theta,\sigma^2)$.

**Plan.** Show that the $n$ observations act like one observation $\bar y$ with variance $\sigma^2/n$; then reuse the previous result.

**Steps.**

1. *Independence turns the joint likelihood into a product.* $p(y\mid\theta)=\prod_i p(y_i\mid\theta)\propto\exp\!\big(-\frac1{2\sigma^2}\sum_i(y_i-\theta)^2\big)$.
2. *Split the sum of squares.* $\sum_i(y_i-\theta)^2=\sum_i(y_i-\bar y)^2+n(\bar y-\theta)^2$.
 Why it holds: write $y_i-\theta=(y_i-\bar y)+(\bar y-\theta)$, square, and sum; the cross term is $2(\bar y-\theta)\sum_i(y_i-\bar y)=0$.
3. *Drop the part without $\theta$.* $p(y\mid\theta)\propto\exp\!\big(-\frac{n(\bar y-\theta)^2}{2\sigma^2}\big)=\exp\!\big(-\frac{(\bar y-\theta)^2}{2\sigma^2/n}\big)$.
4. *Recognise.* This is the likelihood of a single observation $\bar y$ with variance $\sigma^2/n$.
5. *Reuse.* Replace $y$ by $\bar y$ and $\sigma^2$ by $\sigma^2/n$ in the result of derivation 2.

**Result.** $\dfrac1{\tau_n^2}=\dfrac1{\tau_0^2}+\dfrac n{\sigma^2}$, $\quad\mu_n=\dfrac{\mu_0/\tau_0^2+n\bar y/\sigma^2}{1/\tau_0^2+n/\sigma^2}$.

**In words.** Each observation adds $1/\sigma^2$ of precision. The data enter only through $\bar y$ (it is sufficient).

**Check.** A prior with $\tau_0^2=\sigma^2/\kappa$ adds exactly as much precision as $\kappa$ observations.

---

## 4. The predictive distribution, two ways

**Goal.** The distribution of a new observation $\tilde y$ after seeing $y$, in the normal model above.

**Start.** $\tilde y\mid\theta\sim\mathrm N(\theta,\sigma^2)$; $\theta\mid y\sim\mathrm N(\mu_n,\tau_n^2)$.

### Way 1: the definition

1. *Bring $\theta$ in and average it out.* $p(\tilde y\mid y)=\int p(\tilde y,\theta\mid y)\,d\theta$.
 Rule used: marginalising. Why: we know how $\tilde y$ behaves for a given $\theta$, so we introduce $\theta$ and then remove it.
2. *Product rule.* $p(\tilde y,\theta\mid y)=p(\tilde y\mid\theta,y)\,p(\theta\mid y)$.
3. *Conditional independence.* $p(\tilde y\mid\theta,y)=p(\tilde y\mid\theta)$.
 Why: once $\theta$ is known, the old data tell us nothing more about a new observation. This is an assumption of the model (observations independent given $\theta$), and it is the step learners most often miss.
4. *Result of 1 to 3.* $p(\tilde y\mid y)=\int p(\tilde y\mid\theta)\,p(\theta\mid y)\,d\theta$: the prediction for each $\theta$, weighted by the posterior plausibility of that $\theta$.

### Way 2: no integral

Write $\tilde y=\theta+\varepsilon$ with $\varepsilon\sim\mathrm N(0,\sigma^2)$ independent of $\theta$.

1. *Shape.* A sum of two independent normal quantities is normal. So $\tilde y\mid y$ is normal and we only need its mean and variance.
2. *Mean, by the law of total expectation.* $\mathrm E(\tilde y\mid y)=\mathrm E\big(\mathrm E(\tilde y\mid\theta,y)\mid y\big)=\mathrm E(\theta\mid y)=\mu_n$.
3. *Variance, by the law of total variance.* $\mathrm{var}(\tilde y\mid y)=\mathrm E\big(\mathrm{var}(\tilde y\mid\theta,y)\mid y\big)+\mathrm{var}\big(\mathrm E(\tilde y\mid\theta,y)\mid y\big)=\mathrm E(\sigma^2\mid y)+\mathrm{var}(\theta\mid y)=\sigma^2+\tau_n^2$.

**Result.** $\tilde y\mid y\sim\mathrm N(\mu_n,\ \sigma^2+\tau_n^2)$.

**In words.** Centre: our best guess of $\theta$. Spread: noise in a new observation plus our remaining uncertainty about $\theta$.

**Check.** As $n\to\infty$, $\tau_n^2\to0$ and the predictive variance tends to $\sigma^2$, not to zero: more data make us sure of $\theta$, not of the next observation.

**Binomial version.** For one new trial after $y$ successes in $n$ with a Beta$(\alpha,\beta)$ prior: $\Pr(\tilde y=1\mid y)=\int\theta\,p(\theta\mid y)\,d\theta=\mathrm E(\theta\mid y)=\dfrac{\alpha+y}{\alpha+\beta+n}$. For two new trials, both successes: $\mathrm E(\theta^2\mid y)$, which is not the square of the previous number, because the two trials share the same unknown $\theta$.

---

## 5. Marginal and predictive by division

**Goal.** The distribution of a count $y$ when $y\mid\theta\sim\mathrm{Poisson}(\theta)$ and $\theta\sim\mathrm{Gamma}(\alpha,\beta)$, without integrating.

**Plan.** Bayes' rule says $p(\theta\mid y)=p(\theta)p(y\mid\theta)/p(y)$. Rearranged, $p(y)=\dfrac{p(\theta)\,p(y\mid\theta)}{p(\theta\mid y)}$, and this holds for every $\theta$. All three pieces on the right are known, with their constants.

**Steps.**

1. *The pieces.* $p(\theta)=\dfrac{\beta^\alpha}{\Gamma(\alpha)}\theta^{\alpha-1}e^{-\beta\theta}$; $\ p(y\mid\theta)=\dfrac{\theta^ye^{-\theta}}{y!}$; and from the conjugate update $\theta\mid y\sim\mathrm{Gamma}(\alpha+y,\beta+1)$, so $p(\theta\mid y)=\dfrac{(\beta+1)^{\alpha+y}}{\Gamma(\alpha+y)}\theta^{\alpha+y-1}e^{-(\beta+1)\theta}$.
2. *Divide.* In $\dfrac{p(\theta)p(y\mid\theta)}{p(\theta\mid y)}$ the powers of $\theta$ are $\theta^{\alpha-1+y}$ over $\theta^{\alpha+y-1}$ and the exponentials are $e^{-(\beta+1)\theta}$ over $e^{-(\beta+1)\theta}$. Everything with $\theta$ cancels, as it must, because the left side does not depend on $\theta$.
3. *What is left.* $p(y)=\dfrac{\Gamma(\alpha+y)}{\Gamma(\alpha)\,y!}\cdot\dfrac{\beta^\alpha}{(\beta+1)^{\alpha+y}}$.

**Result.** $p(y)=\dfrac{\Gamma(\alpha+y)}{\Gamma(\alpha)\,y!}\Big(\dfrac\beta{\beta+1}\Big)^{\alpha}\Big(\dfrac1{\beta+1}\Big)^{y}$: a negative binomial.

**In words.** A Poisson count whose rate is uncertain is more spread out than a Poisson. Mean $\alpha/\beta$; variance $\alpha/\beta+\alpha/\beta^2$ (Poisson noise plus variation in the rate, from the law of total variance).

**Check.** The cancellation in step 2 is the check: if any $\theta$ survived, the posterior in step 1 would be wrong.

---

## 6. Normal data, mean and variance unknown

**Goal.** The posterior of $\mu$ when $y_1,\dots,y_n\sim\mathrm N(\mu,\sigma^2)$ and both are unknown, with the vague prior $p(\mu,\sigma^2)\propto1/\sigma^2$.

**Plan.** (a) Write the joint posterior. (b) Given $\sigma^2$ it is the known-variance problem. (c) Average $\mu$ out to get the posterior of $\sigma^2$. (d) Average $\sigma^2$ out to get the posterior of $\mu$.

**Steps.**

1. *Joint posterior.* Likelihood $\propto(\sigma^2)^{-n/2}\exp\!\big(-\frac1{2\sigma^2}\sum(y_i-\mu)^2\big)$. Keep $(\sigma^2)^{-n/2}$ this time.
 Why: $\sigma^2$ is now unknown, so factors containing it are no longer constants.
 Times the prior: $p(\mu,\sigma^2\mid y)\propto(\sigma^2)^{-n/2-1}\exp\!\big(-\frac1{2\sigma^2}\sum(y_i-\mu)^2\big)$.
2. *Split the sum of squares* as in derivation 3: $\sum(y_i-\mu)^2=(n-1)s^2+n(\bar y-\mu)^2$, with $s^2=\frac1{n-1}\sum(y_i-\bar y)^2$.
 $$p(\mu,\sigma^2\mid y)\propto(\sigma^2)^{-n/2-1}\exp\!\Big(-\frac{(n-1)s^2+n(\bar y-\mu)^2}{2\sigma^2}\Big).$$
3. *Conditional of $\mu$ given $\sigma^2$.* Hold $\sigma^2$ fixed and look at the expression as a function of $\mu$ only: $\exp\!\big(-\frac{n(\mu-\bar y)^2}{2\sigma^2}\big)$. So $\mu\mid\sigma^2,y\sim\mathrm N(\bar y,\sigma^2/n)$.
 Why: this is derivation 3 with a flat prior.
4. *Marginal of $\sigma^2$: integrate $\mu$ out.* The only factor with $\mu$ is the normal kernel of step 3, and $\int\exp\!\big(-\frac{n(\mu-\bar y)^2}{2\sigma^2}\big)d\mu=\sqrt{2\pi\sigma^2/n}$.
 Why: it is an unnormalised normal density; its area is its missing constant.
 This contributes a factor $(\sigma^2)^{1/2}$, so
 $$p(\sigma^2\mid y)\propto(\sigma^2)^{-(n+1)/2}\exp\!\Big(-\frac{(n-1)s^2}{2\sigma^2}\Big).$$
5. *Recognise.* An Inv-$\chi^2(\nu,s^2)$ density is $\propto(\sigma^2)^{-(\nu/2+1)}\exp\!\big(-\frac{\nu s^2}{2\sigma^2}\big)$. With $\nu=n-1$ the power is $-(n+1)/2$. So $\sigma^2\mid y\sim\text{Inv-}\chi^2(n-1,s^2)$.
6. *Marginal of $\mu$: integrate $\sigma^2$ out.* Write $A=(n-1)s^2+n(\mu-\bar y)^2$ (a number once $\mu$ is fixed). We need $\int_0^\infty(\sigma^2)^{-n/2-1}e^{-A/(2\sigma^2)}\,d\sigma^2$.
 Substitute $z=\dfrac A{2\sigma^2}$, so $\sigma^2=\dfrac A{2z}$ and $d\sigma^2=-\dfrac A{2z^2}dz$. The integral becomes $A^{-n/2}\times\int_0^\infty(\text{a function of }z\text{ only})\,dz$. The $z$-integral is a number (a gamma function), so
 $$p(\mu\mid y)\propto A^{-n/2}=\big[(n-1)s^2+n(\mu-\bar y)^2\big]^{-n/2}.$$
7. *Tidy.* Divide inside the bracket by $(n-1)s^2$ (a constant): $p(\mu\mid y)\propto\Big[1+\dfrac{n(\mu-\bar y)^2}{(n-1)s^2}\Big]^{-n/2}$.
8. *Recognise.* A $t_\nu(m,c^2)$ density is $\propto\big[1+\frac{(\mu-m)^2}{\nu c^2}\big]^{-(\nu+1)/2}$. With $\nu=n-1$, $m=\bar y$, $c^2=s^2/n$ the two match.

**Result.** $\sigma^2\mid y\sim\text{Inv-}\chi^2(n-1,s^2)$; $\ \mu\mid\sigma^2,y\sim\mathrm N(\bar y,\sigma^2/n)$; $\ \mu\mid y\sim t_{n-1}(\bar y,\ s^2/n)$.

**In words.** If we knew $\sigma^2$, $\mu$ would be normal around $\bar y$. We do not, and averaging a normal over the plausible values of its variance gives a curve with heavier tails: the $t$. It is the same interval as the classical one, $\bar y\pm t_{n-1}\,s/\sqrt n$.

**Check.** Large $n$: the $t$ tends to a normal and $\sigma^2$ concentrates at $s^2$, recovering the known-variance answer. By simulation: draw $\sigma^2=(n-1)s^2/X$ with $X\sim\chi^2_{n-1}$, then $\mu\sim\mathrm N(\bar y,\sigma^2/n)$; the $\mu$ draws follow the $t$.

---

## 7. The hierarchical normal model

**Goal.** Posterior for group effects $\theta_1,\dots,\theta_J$, their population mean $\mu$ and spread $\tau$.

**Start.** $y_j\mid\theta_j\sim\mathrm N(\theta_j,\sigma_j^2)$ with $\sigma_j$ known; $\theta_j\mid\mu,\tau\sim\mathrm N(\mu,\tau^2)$; flat prior on $\mu$; prior $p(\tau)$.

**Plan.** Work from the bottom up, each time conditioning on what is above: (a) $\theta_j$ given $\mu,\tau$; (b) $\mu$ given $\tau$; (c) $\tau$ alone. Then simulate from the top down: $\tau$, then $\mu$, then the $\theta_j$.

**Steps.**

1. *$\theta_j$ given $\mu,\tau$.* For one group, the "prior" is $\mathrm N(\mu,\tau^2)$ and there is one observation $y_j$ with variance $\sigma_j^2$. That is derivation 2:
 $$\theta_j\mid\mu,\tau,y\sim\mathrm N(\hat\theta_j,V_j),\quad\hat\theta_j=\frac{y_j/\sigma_j^2+\mu/\tau^2}{1/\sigma_j^2+1/\tau^2},\quad V_j=\frac1{1/\sigma_j^2+1/\tau^2}.$$
 Why the groups separate: given $\mu$ and $\tau$, each $\theta_j$ appears only with its own $y_j$.
2. *Remove the $\theta_j$ to see what the data say about $\mu,\tau$.* $y_j=\theta_j+\text{error}$, where $\theta_j\sim\mathrm N(\mu,\tau^2)$ and the error is $\mathrm N(0,\sigma_j^2)$, independent. A sum of independent normals is normal with variances added:
 $$y_j\mid\mu,\tau\sim\mathrm N(\mu,\ \sigma_j^2+\tau^2).$$
 Why this helps: the $J$ unknown $\theta_j$ are gone without any integral.
3. *$\mu$ given $\tau$.* Now the $y_j$ are $J$ independent measurements of the same $\mu$ with known variances $\sigma_j^2+\tau^2$. Combining independent normal measurements (derivation 2 repeated, flat prior): precisions add and the mean is the precision-weighted average:
 $$\mu\mid\tau,y\sim\mathrm N(\hat\mu,V_\mu),\quad\hat\mu=\frac{\sum_jy_j/(\sigma_j^2+\tau^2)}{\sum_j1/(\sigma_j^2+\tau^2)},\quad V_\mu^{-1}=\sum_j\frac1{\sigma_j^2+\tau^2}.$$
4. *$\tau$ alone, by division* (derivation 5's trick). $p(\tau\mid y)=\dfrac{p(\mu,\tau\mid y)}{p(\mu\mid\tau,y)}$ for any $\mu$.
 Numerator, from step 2: $p(\mu,\tau\mid y)\propto p(\tau)\prod_j\mathrm N(y_j\mid\mu,\sigma_j^2+\tau^2)$.
 Denominator, from step 3: $\mathrm N(\mu\mid\hat\mu,V_\mu)$.
5. *Choose $\mu=\hat\mu$.* The denominator becomes $(2\pi V_\mu)^{-1/2}$, since the exponential is $e^0$.
 Why allowed: the identity holds for every $\mu$, so pick the one that makes it simplest.
 $$p(\tau\mid y)\propto p(\tau)\,V_\mu^{1/2}\prod_j(\sigma_j^2+\tau^2)^{-1/2}\exp\!\Big(-\frac{(y_j-\hat\mu)^2}{2(\sigma_j^2+\tau^2)}\Big).$$
 Keep the factors $(\sigma_j^2+\tau^2)^{-1/2}$ and $V_\mu^{1/2}$: they contain $\tau$. Note $\hat\mu$ and $V_\mu$ depend on $\tau$ too.
6. *Compute.* This is a function of one number, $\tau$. Evaluate it on a grid, normalise, and sample.

**Result.** Draw $\tau$ from step 5, then $\mu$ from step 3, then each $\theta_j$ from step 1.

**In words.** Each group estimate is its own data pulled toward the overall mean; the pull is strong when the group is noisy ($\sigma_j$ large) or the groups are alike ($\tau$ small). How alike they are is itself estimated, and we average over that uncertainty.

**Check.** $\tau\to\infty$: $\hat\theta_j\to y_j$ (no pooling). $\tau\to0$: $\hat\theta_j\to\mu$ and $\hat\mu$ becomes the usual pooled average with weights $1/\sigma_j^2$ (complete pooling). For the eight-schools data that pooled average is $7.7$ with standard error $4.1$.

---

## 8. The normal approximation to a posterior

**Goal.** Approximate any smooth, single-peaked posterior by a normal.

**Plan.** Work with the logarithm of the posterior and replace it by a parabola at its peak. The exponential of a parabola is a normal curve.

**Steps.**

1. *Taylor expansion of $L(\theta)=\log p(\theta\mid y)$ around the mode $\hat\theta$.*
 $$L(\theta)\approx L(\hat\theta)+L'(\hat\theta)(\theta-\hat\theta)+\tfrac12L''(\hat\theta)(\theta-\hat\theta)^2.$$
2. *The middle term is zero.* $L'(\hat\theta)=0$.
 Why: $\hat\theta$ is where the curve peaks, and the slope at a peak is zero.
3. *Exponentiate.* $p(\theta\mid y)\approx\text{const}\times\exp\!\big(\tfrac12L''(\hat\theta)(\theta-\hat\theta)^2\big)$.
4. *Compare with a normal.* $\exp\!\big(-\frac{(\theta-\hat\theta)^2}{2v}\big)$ has $-\frac1{2v}$ in front of the square. Matching: $-\dfrac1{2v}=\dfrac12L''(\hat\theta)$, so $v=\dfrac1{-L''(\hat\theta)}$. At a peak $L''<0$, so $v>0$.

**Result.** $\theta\mid y\approx\mathrm N\big(\hat\theta,\ [I(\hat\theta)]^{-1}\big)$, $\ I(\theta)=-\dfrac{d^2}{d\theta^2}\log p(\theta\mid y)$. With several parameters, $I$ is the matrix of second derivatives and the variance is its inverse.

**In words.** Centre at the peak; a sharp peak (large curvature) means small variance.

**Check.** Binomial with a flat prior: $L=y\log\theta+(n-y)\log(1-\theta)$, mode $\hat\theta=y/n$, $-L''(\hat\theta)=\dfrac n{\hat\theta(1-\hat\theta)}$, so the variance is $\hat\theta(1-\hat\theta)/n$: the familiar formula.

**When it is poor.** Few data, skew, a mode at a boundary, several modes. Transform first ($\log$, logit).

---

## 9. Why the Metropolis rule gives the right distribution

**Goal.** Show that if draws already follow the target $p(\theta\mid y)$, one Metropolis step leaves them following it. (That makes the target the distribution the chain settles into.)

**Start.** Proposal $J(\theta_b\mid\theta_a)$, symmetric: $J(\theta_b\mid\theta_a)=J(\theta_a\mid\theta_b)$. Accept a move from current to proposed with probability $\min(1,r)$, $r=\dfrac{p(\text{proposed}\mid y)}{p(\text{current}\mid y)}$.

**Plan.** Take any two points and show that, at the target distribution, the flow of probability from the first to the second equals the flow back. If every pair is in balance, nothing changes overall.

**Steps.**

1. *Pick two points* $\theta_a,\theta_b$ and label them so that $p(\theta_b\mid y)\ge p(\theta_a\mid y)$.
2. *Flow from $a$ to $b$.* Be at $a$ (probability density $p(\theta_a\mid y)$), propose $b$ (density $J(\theta_b\mid\theta_a)$), accept (probability 1, since the move is uphill):
 $$p(\theta_a\mid y)\,J(\theta_b\mid\theta_a).$$
3. *Flow from $b$ to $a$.* Be at $b$, propose $a$, accept with probability $r=p(\theta_a\mid y)/p(\theta_b\mid y)$:
 $$p(\theta_b\mid y)\,J(\theta_a\mid\theta_b)\,\frac{p(\theta_a\mid y)}{p(\theta_b\mid y)}=p(\theta_a\mid y)\,J(\theta_a\mid\theta_b).$$
4. *Compare.* By symmetry of $J$ the two flows are equal.

**Result.** The target distribution is unchanged by a step: it is the stationary distribution of the chain.

**In words.** Uphill moves are always taken; downhill moves are taken just often enough to cancel them. The acceptance rule is built to make that true.

**Check.** Only the ratio of the target at two points was used, so any constant multiplying the target cancels. For a non-symmetric proposal the same argument needs $r$ to include the ratio of proposal densities (Metropolis-Hastings).

---

## 10. Why EM goes uphill

**Goal.** Show that each EM step cannot lower $\log p(\phi\mid y)$, where $\gamma$ is the part we average over.

**Plan.** Write $\log p(\phi\mid y)$ as a difference of two terms. Show that an EM step raises the first and cannot raise the second.

**Steps.**

1. *Product rule, rearranged, in logs.* $p(\gamma,\phi\mid y)=p(\gamma\mid\phi,y)\,p(\phi\mid y)$, so
 $$\log p(\phi\mid y)=\log p(\gamma,\phi\mid y)-\log p(\gamma\mid\phi,y).$$
2. *Average both sides over $\gamma$* drawn from $p(\gamma\mid\phi^{\text{old}},y)$. The left side has no $\gamma$, so it is unchanged:
 $$\log p(\phi\mid y)=\underbrace{\mathrm E_{\text{old}}\log p(\gamma,\phi\mid y)}_{Q(\phi)}-\underbrace{\mathrm E_{\text{old}}\log p(\gamma\mid\phi,y)}_{H(\phi)}.$$
3. *The M-step raises $Q$.* It chooses $\phi^{\text{new}}$ to maximise $Q$, so $Q(\phi^{\text{new}})\ge Q(\phi^{\text{old}})$.
4. *$H$ is largest at $\phi^{\text{old}}$.* $H(\phi)$ is the average, under one distribution, of the log density of another; that is largest when the two are the same (the fact that a Kullback-Leibler divergence is never negative). So $H(\phi^{\text{new}})\le H(\phi^{\text{old}})$.
5. *Combine.* $\log p(\phi^{\text{new}}\mid y)=Q(\phi^{\text{new}})-H(\phi^{\text{new}})\ge Q(\phi^{\text{old}})-H(\phi^{\text{old}})=\log p(\phi^{\text{old}}\mid y)$.

**Result.** The marginal posterior density of $\phi$ never decreases from one EM iteration to the next.

**In words.** We never compute the hard function directly; we climb an easier one that is guaranteed to take the hard one up with it.

**Check.** In practice, print $\log p(\phi\mid y)$ each iteration; if it ever drops, there is a bug.

---

## 11. A Newton step is a weighted regression (and the prior is extra rows)

**Goal.** Find the posterior mode of the coefficients $\beta$ in a generalised linear model, and see why the standard algorithm is "weighted least squares, repeated".

**Start.** Linear predictor $\eta_i=X_i\beta$. Observation $i$ contributes a log-likelihood $L_i(\eta_i)$ that depends on $\beta$ only through $\eta_i$. Prior $\beta\sim\mathrm N(m,S_0)$. Log posterior, up to a constant:
$$L(\beta)=\sum_iL_i(X_i\beta)-\tfrac12(\beta-m)^TS_0^{-1}(\beta-m).$$

**Plan.** Newton's method replaces $L$ by its second-order Taylor approximation at the current guess and jumps to the top of that parabola. We compute the two derivatives it needs, write the update, then rearrange it until it looks like a regression.

**Steps.**

1. *First derivative.* By the chain rule, $\dfrac{\partial L_i}{\partial\beta}=X_i^T\,L_i'(\eta_i)$. Write $g_i=L_i'(\eta_i)$ and stack them in a vector $g$:
 $$\frac{dL}{d\beta}=X^Tg-S_0^{-1}(\beta-m).$$
 Why the second term: the derivative of $-\tfrac12(\beta-m)^TS_0^{-1}(\beta-m)$ is $-S_0^{-1}(\beta-m)$, the matrix version of differentiating $-\tfrac12(\beta-m)^2/s^2$.
2. *Second derivative.* Differentiate again. Write $w_i=-L_i''(\eta_i)$ (positive when the log-likelihood is concave) and $W=\mathrm{diag}(w_i)$:
 $$\frac{d^2L}{d\beta\,d\beta^T}=-X^TWX-S_0^{-1}.$$
3. *Newton update.* New value $=$ old value $-$ (second derivative)$^{-1}\times$ (first derivative):
 $$\beta^{\text{new}}=\beta+\big(X^TWX+S_0^{-1}\big)^{-1}\big[X^Tg-S_0^{-1}(\beta-m)\big].$$
 This is where the prior enters the update: it adds $S_0^{-1}$ to the curvature and $-S_0^{-1}(\beta-m)$ to the slope.
4. *Multiply both sides by $\big(X^TWX+S_0^{-1}\big)$ and collect.* The terms $S_0^{-1}\beta$ cancel:
 $$\big(X^TWX+S_0^{-1}\big)\beta^{\text{new}}=X^TWX\beta+X^Tg+S_0^{-1}m.$$
5. *Introduce pseudo-data.* Since $X\beta=\eta$, the first two terms on the right are $X^TW\big(\eta+W^{-1}g\big)$. Define $z_i=\eta_i+g_i/w_i$:
 $$\big(X^TWX+S_0^{-1}\big)\beta^{\text{new}}=X^TWz+S_0^{-1}m.$$
6. *Recognise it.* This is exactly the equation solved by a weighted regression of $z$ on $X$ in which observation $i$ has variance $1/w_i$, together with a normal prior $\mathrm N(m,S_0)$ on $\beta$; equivalently, with extra "data rows" saying $\beta_k\approx m_k$.

**Result.** Each Newton step is: compute $z_i=\eta_i+g_i/w_i$ and $w_i$ at the current $\beta$, then do weighted least squares with the prior as extra rows. Repeat until $\beta$ stops changing. At the mode, $\big(X^TWX+S_0^{-1}\big)^{-1}$ is the covariance of the normal approximation.

**Logistic case.** $L_i=y_i\eta_i-n_i\log(1+e^{\eta_i})$, so $g_i=y_i-n_ip_i$ and $w_i=n_ip_i(1-p_i)$ with $p_i=\operatorname{logit}^{-1}(\eta_i)$. Then $z_i=\eta_i+\dfrac{y_i-n_ip_i}{n_ip_i(1-p_i)}$ with variance $\dfrac1{n_ip_i(1-p_i)}$.

**In words.** Near the current guess, each binomial or Poisson observation behaves like a normal observation of the linear predictor, with a variance that depends on where we are. Fit the regression, move, recompute, fit again.

**Check.** Normal data with known variance: $L_i=-\frac{(y_i-\eta_i)^2}{2\sigma^2}$ gives $g_i=(y_i-\eta_i)/\sigma^2$, $w_i=1/\sigma^2$, $z_i=y_i$: one step is ordinary least squares, as it should be. (On the bioassay data with $\mathrm N(0,10^2)$ and $\mathrm N(0,2.5^2)$ priors, the iteration and a general optimiser agree on the mode $(0.20,\ 3.55)$.)

---

## 12. The variational lower bound

**Goal.** Show why maximising one computable quantity brings an approximating distribution $g(\theta)$ as close as possible to the posterior.

**Start.** The distance used: $\mathrm{KL}(g\,\|\,p)=\mathrm E_g\big[\log g(\theta)-\log p(\theta\mid y)\big]$, an average over $\theta$ drawn from $g$. It is zero when $g$ is the posterior and positive otherwise. Problem: it contains $p(\theta\mid y)$, which we cannot compute.

**Plan.** Replace the posterior by joint over marginal, and separate the part we cannot compute from the part we can.

**Steps.**

1. *Bayes' rule in logs.* $\log p(\theta\mid y)=\log p(\theta,y)-\log p(y)$.
2. *Substitute.* $\mathrm{KL}=\mathrm E_g\big[\log g(\theta)-\log p(\theta,y)\big]+\log p(y)$.
 Why $\log p(y)$ comes outside the average: it does not contain $\theta$.
3. *Rearrange.*
 $$\log p(y)=\underbrace{\mathrm E_g\big[\log p(\theta,y)-\log g(\theta)\big]}_{\text{lower bound}}+\mathrm{KL}\big(g\,\|\,p(\theta\mid y)\big).$$
4. *Read it.* The left side is a fixed number: it does not depend on $g$. So whatever raises the first term on the right lowers the second by the same amount.

**Result.** Maximising $\mathrm E_g[\log p(\theta,y)-\log g(\theta)]$ over $g$ minimises the divergence from the posterior, and this quantity needs only the joint density, prior times likelihood.

**In words.** We cannot measure the distance to the posterior directly, but we can measure something that differs from it by a constant.

**Check.** If $g$ is the exact posterior, the divergence is zero and the bound equals $\log p(y)$. Since the divergence is never negative, the first term can never exceed $\log p(y)$: hence "lower bound".

**Why the result is too narrow.** This divergence averages over $g$. Wherever $g$ puts probability and the posterior has almost none, $\log g-\log p$ is huge; wherever the posterior has probability and $g$ has none, nothing is charged. The best $g$ therefore hides inside the posterior, and with independent factors it cannot follow a correlated shape at all.

---

## 13. Prediction from a Gaussian process

**Goal.** Given noisy observations $y$ of an unknown function at inputs $x$, find the distribution of the function's values $\tilde\mu$ at new inputs $\tilde x$.

**Start.** Prior: the function is a Gaussian process with mean 0 and covariance function $k$, which means that any set of its values is jointly normal with covariances given by $k$. Data: $y_i=\mu(x_i)+\epsilon_i$, $\epsilon_i\sim\mathrm N(0,\sigma^2)$. Notation: $K$ = covariances among the observed inputs, $K_*$ = between new and observed, $K_{**}$ = among the new.

**Plan.** There is nothing to integrate. Write the joint normal distribution of (observations, new values) and apply the formula for a conditional of a multivariate normal.

**Steps.**

1. *Joint distribution.*
 $$\begin{pmatrix}y\\ \tilde\mu\end{pmatrix}\sim\mathrm N\left(0,\ \begin{pmatrix}K+\sigma^2I&K_*^T\\ K_*&K_{**}\end{pmatrix}\right).$$
 Why $\sigma^2I$ appears only in the top-left block: the noise is added to the observations only and is independent of everything else.
2. *Conditional of a joint normal.* If $(U,V)$ are jointly normal, $U$ given $V$ is normal with
 $$\mathrm E(U\mid V)=\mathrm E(U)+\mathrm{cov}(U,V)\,\mathrm{var}(V)^{-1}\big(V-\mathrm E(V)\big),\qquad \mathrm{var}(U\mid V)=\mathrm{var}(U)-\mathrm{cov}(U,V)\,\mathrm{var}(V)^{-1}\mathrm{cov}(V,U).$$
3. *Substitute* $U=\tilde\mu$, $V=y$:
 $$\mathrm E(\tilde\mu\mid y)=K_*(K+\sigma^2I)^{-1}y,\qquad \mathrm{var}(\tilde\mu\mid y)=K_{**}-K_*(K+\sigma^2I)^{-1}K_*^T.$$

**Result.** The two formulas of step 3. To predict a new observation instead of the function, add $\sigma^2$ to the variance.

**In words.** The prediction is a weighted sum of the observed values, with large weights for observations whose inputs are close to the new one (large entries of $K_*$). The uncertainty is the prior uncertainty minus what the data explained, and it does not depend on the observed $y$ values, only on where they were taken.

**Check.** One observation, and the new point is the same input: with $k(x,x)=\tau^2$ the mean is $\dfrac{\tau^2}{\tau^2+\sigma^2}\,y$ and the variance $\dfrac{\tau^2\sigma^2}{\tau^2+\sigma^2}$: the normal-mean result of derivation 2 with prior mean 0. A new point far from all data: $K_*\approx0$, so the prediction returns to the prior, mean 0 and variance $K_{**}$.

---

## 14. Why the posterior concentrates on the right value

**Goal.** Show that with more and more data the posterior probability of the true parameter value goes to one. (Shown for a parameter with finitely many possible values; the continuous case has the same idea.)

**Start.** $y_1,\dots,y_n$ independent from $p(y\mid\theta_0)$. Prior probabilities $p(\theta)$, with $p(\theta_0)>0$.

**Plan.** Compare each other value $\theta$ with $\theta_0$ through their posterior odds. In logs the odds are a sum of $n$ independent terms; show that the terms are negative on average, so the sum runs off to minus infinity.

**Steps.**

1. *Posterior odds in logs.*
 $$\log\frac{p(\theta\mid y)}{p(\theta_0\mid y)}=\log\frac{p(\theta)}{p(\theta_0)}+\sum_{i=1}^n\log\frac{p(y_i\mid\theta)}{p(y_i\mid\theta_0)}.$$
 Why: Bayes' rule for each, the normalising constant $p(y)$ cancels in the ratio, and independence makes the likelihood a product, which the log turns into a sum.
2. *Average of one term.* Under the true distribution,
 $$\mathrm E\left[\log\frac{p(y_i\mid\theta)}{p(y_i\mid\theta_0)}\right]=-\mathrm{KL}(\theta_0\,\|\,\theta)<0$$
 whenever $\theta$ gives a different distribution from $\theta_0$. Why: this is the definition of the Kullback-Leibler divergence, which is positive unless the two distributions are the same.
3. *Law of large numbers.* A sum of $n$ independent terms with a negative mean behaves like $n$ times that mean, so it goes to $-\infty$.
4. *Conclude.* The first term in step 1 is a fixed number; the sum overwhelms it. The odds of every wrong value against $\theta_0$ go to zero, and there are finitely many wrong values, so their total probability goes to zero.

**Result.** $\Pr(\theta=\theta_0\mid y)\to1$ as $n\to\infty$.

**In words.** Each new observation makes every wrong value lose a little ground on average, and the losses add up. The prior is a fixed head start that is eventually used up.

**Check and limits.** If the prior gives $\theta_0$ probability zero, the first term is $-\infty$ in the wrong direction and no data can fix it. If the model is wrong, the same argument shows concentration at the value whose distribution is closest to the truth in this divergence. If two values give the same distribution for the data, they cannot be told apart, however much data there is.

