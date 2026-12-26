# Example bank

Small examples that carry a lot. Each entry gives the setup, the numbers needed to run it, what it teaches, and when to reach for it. They are the standard teaching examples of the field; describe them in your own words, and say plainly when you are simplifying.

Two rules for using examples:

- **Keep one and come back to it.** The eight-schools data can carry partial pooling, simulation, model checking, model comparison, prior sensitivity, Gibbs, HMC and variational inference. A learner who knows one dataset well sees each new idea as a new question about something familiar.
- **Tell it in a fixed order.** Background in a sentence; the data; the question; the model with a reason for each part; the result; a check ("does this look right?").

## Contents

1. Discrete updates
2. Where probabilities come from
3. One parameter
4. Why pooling is needed
5. Several parameters
6. Hierarchical models
7. Classical comparisons
8. Model checking and comparison
9. Data collection and decisions
10. Computation
11. Regression and later models
12. Examples you can make up on the spot

---

## 1. Discrete updates

### Carrier status
- **Setup.** A woman's brother has an X-linked recessive condition and her father does not, so before other evidence she has probability $1/2$ of being a carrier. Each son of a carrier is affected with probability $1/2$; a non-carrier's sons are unaffected. She has two unaffected sons.
- **Numbers.** Likelihood of the data: $0.25$ if carrier, $1$ if not. Posterior probability of carrier $=\frac{0.5\times0.25}{0.5\times0.25+0.5\times1}=0.20$. Odds form: prior odds $1$, likelihood ratio $0.25$, posterior odds $0.25$. A third unaffected son: $\frac{0.2\times0.5}{0.2\times0.5+0.8\times1}=0.111$.
- **Teaches.** Bayes' rule as a table; odds form; yesterday's posterior as today's prior; a Bayes factor between two discrete hypotheses.
- **Use for.** The first example of anything. Also "what is a Bayes factor".

### Spelling correction
- **Setup.** Someone types a non-word. Three candidate intended words. Prior: how common each word is. Likelihood: how often each would be mistyped this way.
- **Teaches.** Prior from frequencies, likelihood from an error model, and the check afterwards: if the winner looks wrong in context, information is missing from the model (the surrounding words), so improve the prior. Step 3 of the loop in miniature.

---

## 2. Where probabilities come from

### Football point spreads
- **Setup.** For many games, the published point spread and the actual score difference. Outcome minus spread is roughly normal with mean 0 and standard deviation about 14 points.
- **Teaches.** Three ways to get a probability (judgement, raw frequency, model). Raw frequencies jump around when few games share a spread; the normal model gives smooth, sensible numbers: $\Pr(\text{favourite wins})=\Phi(\text{spread}/14)$. A model is a useful approximation, not the truth. Plot first, then model.

### Record linkage
- **Teaches.** Stated probabilities can be checked against outcomes (calibration). Use when a learner thinks Bayesian probabilities are unfalsifiable opinions.

---

## 3. One parameter

### Births with placenta praevia
- **Setup.** Of 980 such births, 437 were girls. In the general population the proportion of girls is about 0.485. Is it lower here?
- **Numbers.** Flat prior: posterior Beta$(438,544)$, mean $0.446$, standard deviation $0.016$, 95% interval $[0.415,0.477]$.
- **Teaches.** The whole one-parameter workflow on one dataset: closed form; the same summaries from 1,000 draws; a normal approximation (better on the logit scale); transforming draws to another quantity (the sex ratio); a table of results under several priors to show insensitivity; a non-conjugate prior done on a grid.
- **Use for.** "How do I actually do an analysis with one parameter."

### Seven successes in ten trials
- **Numbers.** Flat prior: posterior Beta$(8,4)$; probability the next trial succeeds $8/12=0.67$.
- **Use for.** A quick check on any beta and binomial statement; the law of succession $(y+1)/(n+2)$.

### A rate with an informative prior
- **Setup.** Deaths from a disease in a city in one year, Poisson with exposure the population. Prior for the rate built from what is known about typical rates: fix the mean, tune the shape until the upper tail is plausible.
- **Teaches.** Building a gamma prior by matching what is known; exposure; how the posterior tightens and moves toward the data when ten years are observed instead of one.

---

## 4. Why pooling is needed

### The cancer map
- **Setup.** Death rates from a rare cancer in thousands of counties. Map the counties with the highest rates: mostly rural, sparsely populated. Map the lowest: also rural and sparsely populated.
- **Explanation.** With a small population, zero cases gives the lowest possible rate and one or two cases gives one of the highest. The extremes are noise.
- **Model.** $y_j\sim\mathrm{Poisson}(n_j\theta_j)$, $\theta_j\sim\mathrm{Gamma}(\alpha,\beta)$, so $\mathrm E(\theta_j\mid y_j)=\frac{\alpha+y_j}{\beta+n_j}$: for a small county the prior dominates, for a large one the data do.
- **Teaches.** The best intuition there is for shrinkage. Also the prior predictive distribution: simulate counties from the model and see that small ones produce the extremes.
- **Use for.** Motivating hierarchical models before any formula.

---

## 5. Several parameters

### Speed of light
- **Setup.** 66 measurements from an 1882 experiment, recorded as deviations; mean 26.2, standard deviation 10.8; two measurements far below the rest.
- **Numbers.** Normal model, standard vague prior: 95% interval for the mean about $[23.6,28.9]$, by formula ($t_{65}$) and by simulation (draw $\sigma^2$, then $\mu$).
- **Sting.** On the same scale the modern value is 33.0, outside the interval.
- **Teaches.** The two-parameter normal analysis; simulation agreeing with algebra; and that an interval is only as good as the model and the experiment. Later, the posterior predictive check: the smallest observation is far below the smallest value in every replicated dataset, so the normal model does not describe the outliers; the sample variance, by contrast, always passes and is a useless check.

### Pre-election poll
- **Setup.** 1,447 respondents: 727 for one candidate, 583 for the other, 137 other or no opinion.
- **Numbers.** Flat prior: Dirichlet$(728,584,138)$. Draw 1,000 vectors, compute $\theta_1-\theta_2$ for each; essentially all are positive.
- **Teaches.** Multinomial and Dirichlet; a derived quantity by simulation instead of integration; then the admission that the sampling was not simple random, which motivates modelling the design.

### Bioassay
- **Setup.** Four dose levels (log dose $-0.86,-0.30,-0.05,0.73$), five animals at each, deaths $0,1,3,5$. Model: $\operatorname{logit}\Pr(\text{death})=\alpha+\beta x$.
- **Numbers.** Rough estimate from a standard fit about $(0.8,7.7)$ with large standard errors. Grid over roughly $\alpha\in[-5,10]$, $\beta\in[-10,40]$.
- **Teaches.** Reaching a model by rejecting simpler ones; a non-conjugate posterior on a grid; contour plot and scatter of draws; LD50 $=-\alpha/\beta$ computed per draw; a quantity that is meaningless on part of the parameter space (slope not positive), handled by reporting a probability and a conditional distribution. Reused to show where the normal approximation goes wrong with 20 observations.

---

## 6. Hierarchical models

### Rat tumours
- **Setup.** A control group in a current experiment: 4 tumours in 14 rats. Seventy earlier control groups with their own counts.
- **First pass.** Fit a beta distribution to the historical rates (about Beta$(1.4,8.6)$), use it as the prior: posterior Beta$(5.4,18.6)$, mean about $0.22$, well below the raw $4/14=0.29$.
- **Objections.** Data used twice if applied to the historical groups; the fitted prior is treated as known; is it legitimate to estimate a prior at all?
- **Second pass.** Prior on $(\alpha,\beta)$, joint analysis of all 71 groups. Estimates are pulled toward the population mean (about 0.14), small experiments more.
- **Teaches.** "Where does the prior come from?" and the step from an estimated prior to a full hierarchical model.

### Divorce rates (a guessing game)
- **Setup.** Eight states' divorce rates; you are shown seven without names and asked about the eighth. Then you are told which states they are, or that the eighth is Nevada.
- **Teaches.** Exchangeability as "labels carry no information"; exchangeable is not independent; knowledge that singles out a unit breaks exchangeability and should become a covariate.

### Eight schools
- **Setup.** A coaching programme for a standardised test was evaluated separately in eight schools. Each school gives an estimated effect and a standard error.

| School | A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|---|
| Estimate $y_j$ | 28 | 8 | $-3$ | 7 | $-1$ | 1 | 18 | 12 |
| Standard error $\sigma_j$ | 15 | 10 | 16 | 11 | 9 | 11 | 10 | 18 |

- **Two naive analyses.** Separate: school A's effect is $28\pm15$, so "an even chance it exceeds 28". Pooled: a common effect $7.7\pm4.1$, so "A and C are certainly equal". Neither statement is believable.
- **Hierarchical result** ($\theta_j\sim\mathrm N(\mu,\tau^2)$, flat priors on $\mu$ and $\tau$). The posterior of $\tau$ is highest at zero but allows values up to about 20, median about 5. School A: median about 10, 95% interval about $[-2,31]$; probability its effect exceeds 28 is a few percent. Intervals for the eight schools overlap heavily but are nearly twice as wide as the pooled one.
- **Questions answered by counting draws.** Probability the best programme's effect exceeds 28: under 10%. Probability A is better than C: about 0.7.
- **Key picture.** Each school's conditional mean as a function of $\tau$: all equal to 7.7 at $\tau=0$, fanning out to the raw estimates as $\tau$ grows, with the posterior of $\tau$ drawn underneath.
- **Reuse.** Checking (replicated maxima, minima, means, spreads are all typical of the model); sensitivity (list the assumptions; try a $t$ population); comparison (no pooling, complete pooling, hierarchical in one table); priors on $\tau$ (uniform, inverse-gamma, half-Cauchy; three schools only); robustness (change one estimate to 100); Gibbs, HMC, variational inference, and a Stan program.

### Beta-blocker trials (meta-analysis)
- **Setup.** 22 trials of a heart drug, each with deaths in treated and control groups. Summarise each by a log odds ratio and its standard error; same normal hierarchical model.
- **Numbers.** Mean effect $\mu$: 95% interval about $[-0.37,-0.11]$ on the log-odds scale, odds ratio $[0.69,0.90]$. Complete pooling gives $[0.70,0.85]$, too narrow. Median of $\tau$ about 0.13. For a new study there is roughly a 10% chance the effect is harmful.
- **Teaches.** Three estimands (average, existing study, new study); what assuming $\tau=0$ costs.

---

## 7. Classical comparisons

### Mothers and daughters
- **Setup.** Heights with a known population mean (160 cm) and correlation 0.5. Predict a daughter's height from her mother's.
- **Teaches.** The sensible prediction lies between the mother's height and the population mean: regression to the mean, which is what a posterior mean does. The estimate that is "unbiased" given the daughter's height predicts a daughter 20 cm above average for a mother 10 cm above, which is silly.

### One observation, $y=1$
- **Setup.** $y\sim\mathrm N(\theta,1)$, flat prior, observe 1.
- **Numbers.** One-sided $p$-value 0.16: "not significant". $\Pr(\theta>0\mid y)=0.84$.
- **Teaches.** The difference between a verdict and a probability statement.

---

## 8. Model checking and comparison

### A sequence of zeros and ones
- **Setup.** A binary sequence in which like values come in runs; model: independent trials.
- **Teaches.** Choose a test quantity for what the model ignores: the number of switches. The observed count is far lower than in replications.

### Municipal populations
- **Setup.** Estimate the total population of 804 municipalities from a random sample of 100.
- **Sequence.** Normal model: an interval that includes negative totals. Lognormal: a tight, attractive interval, but replicated sample totals are all below the observed one, so it fails on exactly the quantity of interest. A wider family passes the check and gives a wide interval.
- **Teaches.** A model can fit most of the data and still be wrong for the estimand. Check the thing you care about. Use what you know (totals are positive).
- **Second half.** With a second sample, the family that fits the data best gives absurd totals (typical simulated totals tens of times too large), because a total depends on the largest municipalities, about which a sample of 100 says almost nothing. Adding one piece of knowledge, that no municipality has more than five million people, gives sensible intervals. The median, in contrast, is estimated well by every model. Better fit is not a better answer; some questions (totals, means of skewed quantities) need explicit assumptions about the tail.

---

## 9. Data collection and decisions

### Ten sixes
- **Setup.** Someone reports ten rolls of a die, all sixes. Three stories: those were the only ten rolls; the die was rolled sixty times and only the sixes were reported; rolling continued until ten sixes had appeared.
- **Teaches.** The same numbers support different conclusions about the die. "The data" must include how they came to be seen. The shortest opening for the whole subject of design.

### Weighings on a scale
- **Setup.** An object is weighed 100 times with known measurement error; 91 values are recorded. Variations: the scale fails at random; it shows "too heavy" above a known limit; above an unknown limit; values above the limit are simply not recorded and the number of weighings is unknown.
- **Teaches.** Missing at random, censoring and truncation as one story with the data held fixed.

### Radon
- **Setup.** A homeowner can remediate (about \$2,000), do nothing, or pay for a measurement first and then decide. A hierarchical model of measurements across the country gives each house a prior for its radon level.
- **Teaches.** Decision under certainty first, then with uncertainty; the value of measuring; a prior that comes from data, not opinion.
- **Detail.** A few thousand accurate long-term measurements and tens of thousands of quick, biased ones are fitted in one model with an indicator for the quick kind, so the good data calibrate the bad. The model's prediction for a house (given its county and whether it has a basement) is that homeowner's prior. The recommendation comes out as thresholds on that prior: low, do nothing; middle, measure and then decide; high, remediate without measuring.

### Treatment choice for a 95-year-old
- **Setup.** A tumour is malignant with probability 0.9. Expected quality-adjusted months of life: radiotherapy $0.9(16.7)+0.1(34.8)-1=17.5$; surgery, with a 35% chance of dying in the operation, $0.65\,[0.9(20.3)+0.1(34.8)-1]=13.5$; no treatment $0.9(5.6)+0.1(34.8)=8.5$. A diagnostic test detects cancer with probability 0.7, gives a false positive with probability 0.02, and itself carries a 5% risk of death.
- **Work.** After a positive test $\Pr(\text{cancer})=\frac{0.9(0.7)}{0.9(0.7)+0.1(0.02)}=0.997$; after a negative one $\frac{0.9(0.3)}{0.9(0.3)+0.1(0.98)}=0.73$. Radiotherapy is the best action in both cases. Expected value with the test: 16.6 months, below 17.5 without it.
- **Teaches.** Work backward from the end of the tree. Information is worth having only if some result would change the action; here none does, and the test has a cost.

---

## 10. Computation

### A two-dimensional normal target
- **Setup.** Target: bivariate normal. Metropolis with a deliberately small jump; Gibbs with correlation 0.8.
- **Teaches.** What a random walk looks like; several chains from scattered starts merging; the staircase of Gibbs; why correlation slows it.

### One model, four programs
- **Setup.** The eight-schools model fitted with Stan, with a hand-written Gibbs sampler, with a parameter-expanded Gibbs sampler and with hand-written Hamiltonian Monte Carlo.
- **Teaches.** Posterior means agree across runs to within simulation error (about one unit against a posterior sd of ten) while the ends of 95% intervals move by several units. Bugs are found by comparing programs with each other and with simpler models: a variance passed as a standard deviation, a parameter confused with its reciprocal, a term missing from the log density. Tuning a Metropolis step by its acceptance rate: jump scale 1 gave 17%, 0.5 gave 32%, 0.3 gave 46%, close to the 44% target for one parameter.

### A small one-way layout
- **Setup.** A handful of measurements in each of four groups, hierarchical normal model with unknown variances.
- **Teaches.** The full list of Gibbs conditionals (each a known conjugate form), starting values taken from the data, and convergence checks.

---

## 11. Regression and later models

| Example | Setup in a line | Teaches |
|---|---|---|
| Incumbency advantage | Vote share regressed on whether the incumbent runs, controlling for the previous vote; one regression per election year | Defining a causal estimand with potential outcomes; choosing controls. The model predicts far too few landslide errors (fails an outlier check) yet reproduces the rate at which seats change party (12.6% observed, 13.6% predicted): inadequate for extremes, adequate for the estimand |
| Election forecasting | State-by-year vote shares with national, regional and state predictors | A plain regression understates uncertainty because errors are shared within a year; add batches of year and region effects |
| A poll with perfect separation | Logistic regression where one group has no positive responses | Maximum likelihood at infinity; a weakly informative prior gives a sensible finite answer |
| Police stops | Counts of stops by group and precinct with past arrests as an offset | Offsets; overdispersion; comparing within precinct |
| State opinions from national polls | Model responses by demographic cell and state, then weight cells by census counts | Partial pooling makes sparse cells usable; poststratification |
| Reaction times | Repeated reaction times; for some people a share of trials is delayed | A mixture built from a scientific idea; hidden indicators; each parameter answers a question. Full workflow: crude estimates, modes from many starts, approximation, simulation, then a check on the smallest and largest within-person spread ($p$ = 0.000 and 1.000), an expanded model with a scientific meaning for the new parameter, and a recheck (0.97 and 0.05): much better, not perfect, and said so |
| Birthdays | Daily births over twenty years | A sum of Gaussian processes for trend, season, weekday and special days. Done in two rounds: hand-picked special days and patterned residuals in the first led to an effect for every day of the year in the second |
| Dilution assay | Measurements at several dilutions with a calibration curve | A nonlinear model built in four stages (curve, measurement error growing with the level, dilution error, priors) uses readings that standard practice discards as below the detection limit: they still fall with dilution, which is signal |
| Toxicokinetics | A differential-equation model with many physiological parameters per person | Informative priors from earlier science are necessary; hierarchical across people |
| A plebiscite poll | 2,074 respondents; "don't know" on some questions. Three crude figures first: 0.93 among those who answered; 0.69 counting "don't know" as no; 0.60 as the most pessimistic count | Treating "don't know" as missing data; the crude figures bracket the answer and show what is at stake. The model gives 0.883 (interval 0.859 to 0.904); the actual result was 0.885 |
| Counts with too little spread | Number of implantations per animal in a toxicology study: mean 12.5, variance 6.8 | A mixture of Poissons, however flexible, cannot fit: mixing only adds spread. A different building block (a normal rounded to whole numbers) does. Check what a "flexible" model cannot do |
| A dose-response curve that cannot go down | Risk of an outcome against an exposure, fitted with a spline | Knowing the curve cannot decrease is prior information; building it in gives a much sharper and more believable estimate than a free curve |

---

## 12. Examples you can make up on the spot

When no classic fits, build a tiny one with round numbers that can be done by hand:

- **Two-value $\theta$.** A coin that is fair or two-headed; update on a run of heads.
- **Beta and binomial.** 7 of 10, then 70 of 100 with the same prior, to show the data taking over.
- **Normal and normal.** Prior $\mathrm N(100,15^2)$, one measurement 130 with error sd 10: posterior precision $1/225+1/100$, mean $\frac{100/225+130/100}{1/225+1/100}=120.8$, sd $8.3$. Shows the answer landing between prior and data, nearer the more precise one.
- **Poisson and gamma.** 3 events in 2 years with prior Gamma$(2,1)$: posterior Gamma$(5,3)$, mean $1.67$ per year.
- **Partial pooling by hand.** Two clinics, one with 2 of 4 successes and one with 50 of 100, and a population prior Beta$(5,5)$: posterior means $7/14=0.50$ and $55/110=0.50$, then change the small clinic to 4 of 4 ($9/14=0.64$, not $1.00$).

Choose numbers so that the prior visibly matters in one case and visibly does not in another.
