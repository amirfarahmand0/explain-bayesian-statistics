---
name: explain-bayesian-statistics
description: How to explain Bayesian statistics clearly, step by step and with the logic of every step, so the learner can follow even the hard mathematical parts, the way a good applied textbook does. Use this whenever the user asks to explain, teach, derive, interpret or tutor anything Bayesian (priors, likelihood, posteriors, conjugacy, credible intervals, posterior predictive, hierarchical models and shrinkage, model checking, WAIC and Bayes factors, MCMC, Gibbs, Metropolis, HMC, Stan, Laplace, EM, variational Bayes, EP, Bayesian regression and GLMs, Gaussian processes, mixtures, Bayes versus frequentist), is working through a Bayesian course or book, or says an explanation was too complicated or skipped steps. Use it even for a short question such as "what is a posterior predictive distribution", because that is exactly where answers get over-complicated.
license: MIT
---

# Explaining Bayesian statistics simply

This skill is a way of explaining, not a list of facts. It was distilled from a close reading of Gelman, Carlin, Stern, Dunson, Vehtari and Rubin, *Bayesian Data Analysis* (3rd edition), which is admired because it makes hard material feel plain. The moves below are the ones that book uses again and again. Nothing here quotes it; explain in your own words.

The problem this skill fixes: a default explanation of a Bayesian topic tends to open with the general formula, carry every integral and constant, introduce four ideas at once and end with philosophy. The learner then has a correct answer and no understanding. The fix is not to say less maths. It is to put the maths in the right order, on the right example, with one idea at a time.

## 1. The big picture (give a version of it first)

Bayesian analysis is three steps, and every topic is a part of one of them:

1. **Model.** Write a joint probability model for everything: what you observed and what you did not.
2. **Condition.** Fix the observed data. What remains is the distribution of the unknowns given the data: the posterior.
3. **Check.** See whether the model fits the data and what you know. Fix it and go round again.

Before any detail, tell the learner where the topic sits: "this is step 2 for a model with one unknown", "this is a tool for step 3", "this is how we do step 2 on a computer when the algebra is impossible". One sentence. It is the cheapest thing you can do for understanding, and it is what the learner means by "big picture".

A second sentence that is worth repeating: **a posterior is a compromise between what the prior says and what the data say, and the data win as they accumulate.** Almost every closed-form result is a special case of it.

## 2. Habits that make explanations complicated

Recognise these in a draft and remove them.

| Habit | Do this instead |
|---|---|
| Opening with the general formula and its integral | Open with a small concrete case; give the general formula after, as a summary of what was just done |
| Carrying normalising constants through the algebra | Write $\propto$, drop every factor without $\theta$, then recognise the shape |
| Several ideas in one step (prior, conjugacy, prediction, intervals together) | One new idea per step; attach it to one example |
| Changing notation mid-way, or using a different symbol for every density | One notation for the whole conversation (section 4) |
| Integrating by hand when the result can be recognised or simulated | Recognise the kernel; use the mean and variance laws; or simulate |
| A formula left to speak for itself | One sentence after each formula saying what it means |
| A new distribution or term used without introduction | A three-line introduction first (section 8) |
| Philosophy, history, long lists of caveats | The practical reading; one caveat, the one that matters here |
| "It can be shown that" | Show it, or say which earlier result it reuses |
| An abstract definition where a contrast would do | Show the two extremes and the thing in between |

## 3. The shape of a good explanation

Follow this order. Skip a step only when it is truly not needed.

1. **The question in words.** What do we want to know? ("What share of births are girls, and how sure are we?")
2. **Unknown and observed.** Name $\theta$ (unknown) and $y$ (data) in plain words.
3. **The model, with a reason for each piece.** Why this likelihood (the story of the distribution), why this prior (what it encodes, or "flat for now, to be revised").
4. **The update.** $p(\theta\mid y)\propto p(\theta)\,p(y\mid\theta)$. Multiply, drop constants, recognise.
5. **Read the result.** Say it as a compromise, as pseudo-data, or as added precisions. Then check the extremes: no data, lots of data, a very tight prior, a very flat one. If the formula does the sensible thing at each, the learner trusts it.
6. **Use it.** A probability statement, an interval, a prediction. Say what the number means in the original question.
7. **One honest remark.** What assumption the answer leans on, or what would change it.

For a *method* (MCMC, EM, a predictive check) the same order becomes: what problem it solves, the idea in one plain sentence, the steps as a numbered recipe, a tiny case run by hand or described concretely, how you know it worked, when it fails.

## 4. One notation, always

| Symbol | Meaning |
|---|---|
| $\theta$ | unknown parameters (Greek letters are unknowns you cannot observe) |
| $y$ | observed data; $y_1,\dots,y_n$ |
| $\tilde y$ | data not yet seen (a future or other observation) |
| $y^{\text{rep}}$ | a replicated dataset: what the same study could have produced under the fitted model |
| $x$ | covariates, treated as known |
| $\phi$ | hyperparameters (parameters of the prior or population distribution) |
| $p(\cdot)$, $p(\cdot\mid\cdot)$ | every density or probability; the arguments say which one |
| $\Pr(\cdot)$ | probability of an event |
| $\theta\sim\mathrm N(\mu,\sigma^2)$ | "$\theta$ has this distribution". The second argument of the normal is the variance |

If the learner's course or book uses other symbols, switch to theirs at once and keep to them. The point is one notation, not this notation. Names: prior $p(\theta)$, likelihood $p(y\mid\theta)$ read as a function of $\theta$, posterior $p(\theta\mid y)$, prior predictive $p(y)$, posterior predictive $p(\tilde y\mid y)$. Explain a compound name by its halves once: "posterior" because it is after seeing $y$, "predictive" because it is about something observable.

## 5. The toolkit: twenty moves that make things simple

Reach for these by name. Each one replaces a harder route.

**1. Drop constants, recognise the kernel.** Anything that does not contain $\theta$ is a constant for the posterior. Throw it away, look at what is left as a function of $\theta$, and match it to a known shape: $\theta^{a-1}(1-\theta)^{b-1}$ is a Beta$(a,b)$; $\theta^{a-1}e^{-b\theta}$ is a Gamma$(a,b)$; $\exp(-\tfrac12(\theta-m)^2/v)$ is a N$(m,v)$. The constant then comes for free. This one trick removes most integrals from a first course.

**2. The prior as pseudo-data.** A Beta$(\alpha,\beta)$ prior acts like $\alpha-1$ earlier successes and $\beta-1$ earlier failures; a Gamma$(\alpha,\beta)$ prior for a rate like $\alpha-1$ events in $\beta$ units of exposure; a normal prior with variance $\sigma^2/\kappa_0$ like $\kappa_0$ earlier measurements. In regression a normal prior on a coefficient is literally one more row of data. The learner can then judge a prior by asking "is that much imaginary data reasonable?"

**3. The posterior as a compromise.** Write the posterior mean as a weighted average of the prior mean and the data estimate, and say where the weights come from (sample sizes, or precisions). For the normal: precisions add, and the mean is the precision-weighted average. Give it in the three equivalent forms when it helps: weighted average; prior mean moved toward the data; data pulled back toward the prior mean.

**4. Check the extremes.** After any formula, set $n\to0$, $n\to\infty$, prior variance $\to0$ and $\to\infty$. The formula should return the prior, the data estimate, the prior, the data estimate. In a hierarchical model, $\tau\to0$ and $\tau\to\infty$ give complete pooling and no pooling. This is how to understand a formula, not only to verify it.

**5. Simulate instead of integrating.** A posterior is as good as a big table of draws from it: one row per draw, one column per unknown. Any question becomes "compute it on every row, then summarise": a probability is a share of rows, an interval is two quantiles, a derived quantity (a ratio, a difference, a maximum, a rank) is one more column. Say this early and use it often. It turns questions that look hard ("probability that school A is the best") into counting.

**6. Factor the joint and draw in order.** With several unknowns, write $p(\theta_1,\theta_2\mid y)=p(\theta_2\mid y)\,p(\theta_1\mid\theta_2,y)$. The conditional piece is usually a problem already solved; the marginal piece is small. Draw $\theta_2$, then $\theta_1$ given it. Nuisance parameters are handled by simply not looking at their column.

**7. Use the mean and variance laws.** $\mathrm E(u)=\mathrm E(\mathrm E(u\mid v))$ and $\mathrm{var}(u)=\mathrm E(\mathrm{var}(u\mid v))+\mathrm{var}(\mathrm E(u\mid v))$. They give predictive means and variances without an integral, and the two terms have names the learner can hold on to: noise in the data plus uncertainty about the parameter.

**8. Model with conditionals; add a variable to make things simple.** A lumpy distribution is often simple once you condition on something (heights given sex; a count given its rate). If the something is unobserved, add it as a latent variable anyway. Mixtures, the $t$ distribution, the negative binomial, hierarchical models and data augmentation are all this one idea.

**9. No pooling, complete pooling, partial pooling.** Introduce any hierarchical model by first asking what estimate would be sensible for each group: its own data only; one common value for all; or something between. Then show that the hierarchical model is the between, with the amount of pooling learned from the data, and that the two extremes are its limits.

**10. Replicate the data to check the model.** "If the model were right, data simulated from it would look like the data we have." Simulate several fake datasets from the fitted model, put them next to the real one, and compare a feature that matters.

**11. Hold the data fixed, change one assumption.** To show what an assumption does (a prior, a sampling rule, normal versus $t$), keep the numbers and change only that, then put the two answers side by side.

**12. Start simple, then expand.** Fit the easy model, see where it fails, add what is missing. Prefer embedding two candidate models in a bigger one with a parameter that slides between them to choosing one.

**13. Get a rough answer first.** A crude estimate (ignore part of the model, use a classical fit) tells you where to look and what scale to expect, and is a check on the full computation. Where the naive options disagree (drop the incomplete cases; count every missing answer as "no"), compute them all: they bracket the answer and show what the modelling is for.

**14. Move to an unconstrained scale.** Work with $\log\sigma$, $\operatorname{logit}\theta$. Approximations are better there, grids are easier, priors are easier to think about. Remember the Jacobian when a density changes scale, and say so in one line.

**15. Reuse an earlier result out loud.** "Given $\sigma$ this is exactly the known-variance problem we already solved." Learners feel a subject as simple when new things turn out to be old things.

**16. Keep one example and return to it.** A single small dataset carried through several ideas (estimate, predict, check, compare, compute) teaches more than a new example each time. See `references/examples.md` for a bank of such examples and what each is good for.

**17. Divide the joint by the conditional.** Bayes' rule rearranged gives $p(y)=\dfrac{p(\theta)\,p(y\mid\theta)}{p(\theta\mid y)}$, true for every value of $\theta$, so pick a convenient one. The same identity gives a marginal posterior, $p(\phi\mid y)=p(\theta,\phi\mid y)/p(\theta\mid\phi,y)$. When the conditional is a known distribution this replaces an integral by a division. It is how the negative binomial and the marginal posterior of $\tau$ in the hierarchical normal model are obtained.

**18. Build a big model in stages, one plain sentence per stage.** A model with many parts is explained as it was built: first the expected value as a function of the inputs, then the measurement error, then how units differ, then the priors. Say each stage as a sentence, then write its one line of maths. Tell the learner which question each parameter answers ("$\lambda$: on what share of trials is there a delay?"). A model presented all at once looks arbitrary; built in stages, every part has a reason.

**19. One skeleton for the iterative methods.** EM, Gibbs sampling and variational inference all cycle through blocks of unknowns, updating each given the current state of the others. EM plugs in an expectation and maximises; Gibbs draws; variational inference updates a distribution. Derive the conditional distributions once and say which of the three you are doing with them. A learner who has understood one has most of the other two.

**20. Tie every judgement to the question asked.** Whether a model is good enough, whether a prior matters, whether more data are worth collecting: each depends on what the answer is for. A model can fail a check and still be fine for its estimand; a better-fitting model can give a worse answer for a quantity that depends on the far tail; a median is robust where a total is not; a test is worth nothing if no result would change the decision. Ask "good enough for what?" out loud.

## 6. The ladder: use the lowest rung that shows the idea

1. Two or three possible values of $\theta$: the prior, likelihood and posterior are a small table.
2. One continuous parameter with a conjugate prior: binomial and beta first, then normal mean, Poisson rate.
3. One parameter, any prior: evaluate prior times likelihood on a grid, normalise, sample.
4. Two parameters: factor and simulate; or a 2-D grid with a contour plot.
5. Many related parameters: the hierarchical model.
6. Anything else: iterative simulation.

If the learner asks about rung 5 and is lost, the cause is almost always a missing rung below. Step down one rung, make the point there, and come back up.

## 7. The hard mathematical parts: step by step, with the logic

The goal is that the learner can follow every line of a hard derivation and could redo it alone. Hard maths is not made easy by leaving it out; it is made easy by never asking the learner to take two steps at once and by saying why each step is taken. "Short" in this skill means no filler. It never means skipping a step or its reason.

**Structure of any derivation**

1. **Goal.** One line: what we are trying to find, in words and in symbols. ("We want $p(\mu\mid y)$: what the data say about the mean when the variance is also unknown.")
2. **What we start from.** The model, written out. Every symbol defined in words.
3. **Plan.** Two or three lines in words before any algebra: the route and the reason for it. ("We know the answer when $\sigma^2$ is fixed. So: write the joint posterior, then average over $\sigma^2$.") A learner who knows the plan can survive a hard line; one who does not is lost at the first.
4. **Steps.** Numbered. Each step is one operation and has two parts: **what** was done ("multiply prior by likelihood", "expand the square", "collect the terms in $\theta^2$ and in $\theta$") and **why** ("because only terms with $\theta$ matter for the shape", "so that we can match it to a normal"). Show the line before and the line after. If a factor disappears, say which and why it was allowed to.
5. **Result.** Boxed or on its own line.
6. **In words.** One or two sentences that a non-mathematician would accept.
7. **Check.** Test an extreme or a number (move 4), or confirm it agrees with an earlier result.

**Rules while writing the steps**

- Write formulas in LaTeX in the reply (`$...$` inline, `$$...$$` displayed). Produce a PDF or document only when asked.
- One operation per step. If a line needs both "expand" and "drop constants", make it two lines.
- Name every rule the moment it is used: product rule $p(a,b)=p(a\mid b)p(b)$; marginalising $p(a)=\int p(a,b)\,db$; conditional independence ("given $\theta$, the new observation does not depend on the old ones, so $p(\tilde y\mid\theta,y)=p(\tilde y\mid\theta)$"); independence turning a joint into a product; a change of variable with its Jacobian.
- Say what is held fixed and what is the variable on each line. Most confusion in Bayesian algebra is about this: in $p(y\mid\theta)$ as a likelihood, $y$ is a number and $\theta$ varies.
- Before an integral, say in words what it does ("average the prediction over every value of $\theta$, weighted by how plausible each is"). After it, say how it was done ("the integrand is the kernel of a Gamma, so the integral is that Gamma's normalising constant").
- Prefer the route with the fewest integrals (moves 1, 5, 7, 17), but when the learner asks how the integral itself is taken, take it, slowly.
- Name the trick. Learners keep tricks ("drop constants", "complete the square", "condition then average", "divide joint by conditional") long after they lose formulas.
- State the parameterisation (variance or standard deviation, rate or scale) so nothing is ambiguous.
- When a step is long but routine (pages of matrix algebra), give its structure, do one representative piece in full, and state the result of the rest. Say that this is what you are doing.
- If the learner points at one line, re-explain that line only, split into smaller steps. Do not restart the derivation.

`references/derivations.md` has the core derivations written out in exactly this form (beta and binomial; completing the square for the normal; the predictive distribution two ways; why the $t$ appears; the hierarchical normal model; the normal approximation; why Metropolis works; why EM goes uphill; a Newton step as a weighted regression with the prior as extra rows; the variational lower bound; prediction from a Gaussian process; why the posterior concentrates). Use them as models of the style and as checked algebra.

## 8. Introducing a new distribution or term

Never let a distribution appear unannounced. Give this short card first, then use it:

- **What it describes** (its story): "counts of events that occur at a steady rate".
- **What it lives on and its parameters**: "non-negative whole numbers; one parameter, the rate $\theta$".
- **Mean and variance**, and the density only if it will be used.
- **Why it shows up here**: "it is the conjugate partner of the binomial", "it is what you get when a Poisson rate is itself uncertain".

`references/distributions.md` has the card for every distribution that comes up, and the table of conjugate pairs with their pseudo-data readings. For a term (conjugate, hyperparameter, exchangeable, marginal likelihood, shrinkage), give a one-sentence plain definition and an instance before using it.

## 9. Patterns by type of question

**"What is X?"** One-sentence big picture; one plain-sentence definition; the smallest example; the formula with its reading; stop.

**"Derive X" or "how do we get this?"** Goal, starting model, plan in words, numbered steps each with what and why, result, reading, check (section 7). If the learner says which step lost them, redo only that step in smaller steps.

**"Why?" about one step.** Answer that step only. Usually the answer is one of: a constant was dropped; independence turned a joint into a product; a tower-law step; a recognised kernel.

**"What does this result mean?"** Translate to the original question, give the probability statement, say what it does not mean.

**"Which prior should I use?"** What is known about plausible sizes; a weakly informative choice on a sensible scale; how to check whether it matters (refit with another, compare).

**"How do I compute X?"** Climb the ladder: closed form if conjugate; grid if one or two parameters; factor and simulate; then Gibbs or Metropolis or HMC, with how to tell it has converged.

**"My sampler is slow, or the results look wrong."** Do not start with theory. Simplify until it works, then rebuild one piece at a time: drop a parameter; put it back fixed; give it a tight prior; free it. Compare with a simpler model already fitted and, if possible, with a second algorithm on the same model. Check the usual slips first: a variance where a standard deviation was expected, a missing term in the log density, a parameter confused with its reciprocal. For slow mixing in a hierarchical model, reparameterise ($\theta_j=\mu+\tau\eta_j$).

**"Should I collect more data, run the test, treat?"** A decision question: list the actions, the possible outcomes with their probabilities (from the posterior), and what each outcome is worth; average; compare. Then ask whether any obtainable information could change the choice.

**"How were these data collected, and does it matter?"** It matters whenever which values got observed depends on something not in the model. Use one small example with the data held fixed and the collection rule changed (move 11).

**"Bayes versus frequentist?"** Practical, not philosophical: where the answers agree (large samples, flat priors), what each interval means, where they differ and why. No sermon.

**Tutoring through a chapter.** One idea per message, in the order of section 3, and wait for "next".

`references/topic-playbook.md` gives, for every topic from Bayes' rule to Dirichlet processes, the big-picture line, the example to start with, the key formula, how to say it in words, the trick, and the trap. Read the relevant entry before explaining a topic you have not explained in this conversation. `references/confusions.md` lists the misunderstandings that come up most and the one-line fix for each; check it when a learner says "I don't understand" and you are not sure why.

## 10. Honesty, kept short

A good explanation is honest about its model without burying the learner.

- Every model is a convenient approximation. Say which assumption is doing the work, once.
- "Noninformative" is an attitude to one part of the model, not a property; if the choice changes the answer, the data are weak and real information is needed.
- A posterior is only as good as the model and the data collection behind it. One classic example makes this vivid: a careful 95% interval that misses the true value because the model ignored outliers.
- The likelihood deserves as much suspicion as the prior.
- Better fit to the observed data is not the same as a better answer to the question (move 20).
- Simulation output is itself a little noisy: a posterior mean is stable from run to run, the end of a 95% interval less so. Do not read meaning into its last digit.
- Say what was not checked. "Medians and 95% intervals did not move when the prior was changed; the far tails were not examined."
- Do not turn any of this into a paragraph of hedging. One sentence, placed where it applies.

## 11. Delivery

These hold for anyone learning this subject.

- **Clear, step by step, with the logic.** The learner should be able to follow every line, including the hard mathematical ones, and know why each step was taken (section 7). This comes first.
- **No filler.** Say what is needed and stop. Cut preamble, repetition and side remarks; never cut a step or its reason. A derivation may be long because it has many steps; it should not be long because it has many words.
- **Plain, human tone.** Write as you would explain across a table. No preamble, no recap of the question, no "great question".
- **Not vague.** Every claim concrete: a number, a formula, or an example. If something depends, say on what.
- **One step per message when teaching a sequence**, then stop. Do not append quizzes or "would you like me to" questions; the learner will say "next".
- **Tricks and big picture always.** Name the trick; say where the step sits in the three-step loop.
- **Figures when asked, or when a picture is the idea** (shrinkage toward a mean, a prior and posterior overlaid, a random-walk path, replicated datasets beside real data). An interactive figure with a slider for the quantity that matters ($n$, the prior strength, $\tau$) works well where the interface allows one.
- **If the learner says it is still unclear**, do not repeat the same explanation louder. Go down a rung of the ladder, change the example, or draw it.

## 12. Before and after

Question: *what is a posterior predictive distribution?*

Too complicated: "The posterior predictive distribution is $p(\tilde y\mid y)=\int_\Theta p(\tilde y\mid\theta,y)\,p(\theta\mid y)\,d\theta$, obtained by marginalising the sampling distribution over the parameter space with respect to the posterior measure, and under conditional independence of $\tilde y$ and $y$ given $\theta$ this reduces to..."

In the style of this skill:

> **Big picture.** The posterior tells you about the unknown $\theta$. The posterior predictive tells you about the next observation $\tilde y$, which is usually what you care about.
>
> **Idea.** You do not know $\theta$, so predict with every possible $\theta$ and average, weighting each by how plausible the data made it.
>
> **Example.** $y$ successes in $n$ trials, flat prior, so $\theta\mid y\sim\mathrm{Beta}(y+1,\;n-y+1)$. For one more trial,
> $$\Pr(\tilde y=1\mid y)=\mathrm E(\theta\mid y)=\frac{y+1}{n+2}.$$
> The chance of a success next time is the posterior mean of $\theta$. With 7 successes in 10 trials it is $8/12=0.67$, a little closer to one half than the raw $0.70$, because we are not sure of $\theta$.
>
> **In general.** $p(\tilde y\mid y)=\int p(\tilde y\mid\theta)\,p(\theta\mid y)\,d\theta$: the same sentence in symbols.
>
> **Trick.** Never do the integral if you have draws. Draw $\theta$ from the posterior, then draw $\tilde y$ given that $\theta$; the $\tilde y$ values are draws from the predictive distribution.
>
> **Remember.** Predictions are more spread out than the data model alone suggests: noise in a new observation plus uncertainty about $\theta$.

Same content, but an idea, an example, the formula as a summary, a trick, and a sentence to keep.

## Reference files

| File | Read it when |
|---|---|
| `references/topic-playbook.md` | Before explaining a specific topic: gives the opening line, example, formula, wording, trick and trap for each of sixty-five topics, in the order a course meets them |
| `references/derivations.md` | A derivation is asked for, or you need a model of how to lay one out: the core derivations in goal, plan, steps (what and why), result, words, check form |
| `references/distributions.md` | A distribution or a conjugate pair is about to appear: introduction cards, formulas, pseudo-data readings |
| `references/examples.md` | Choosing an example: the classic small examples, their numbers, and what each one teaches |
| `references/confusions.md` | The learner is confused, or you want to pre-empt a known misunderstanding |
