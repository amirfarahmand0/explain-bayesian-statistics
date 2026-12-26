# explain-bayesian-statistics

An agent skill that makes Claude explain Bayesian statistics the way a good applied textbook does: one idea at a time, an example before the general formula, and a reason for every line of algebra.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

```bash
npx skills add amirfarahmand0/explain-bayesian-statistics
```

[Claude Code](#claude-code) · [Claude apps](#claude-apps) · [Other agents](#other-agents)

## The problem

Ask an assistant what a posterior predictive distribution is, and the answer often opens with the general integral, carries every constant, introduces four ideas at once and ends with a paragraph on philosophy. All of it is correct, and a student who reads it still can't do the next exercise.

This skill came out of a graduate course in Bayesian inference where the explanations kept arriving in that form. It keeps all the mathematics and reorders it. The smallest example comes first, the formula follows as a summary of what the example showed, and each step of a derivation says what was done and why.

## What changes

Question: *what is a posterior predictive distribution?*

A typical answer:

> The posterior predictive distribution is $p(\tilde y\mid y)=\int_\Theta p(\tilde y\mid\theta,y)p(\theta\mid y)d\theta$, obtained by marginalising the sampling distribution over the parameter space with respect to the posterior measure, and under conditional independence of $\tilde y$ and $y$ given $\theta$ this reduces to...

The answer the skill asks for:

> **Big picture.** The posterior tells you about the unknown $\theta$. The posterior predictive tells you about the next observation $\tilde y$, which is usually what you care about.
>
> **Idea.** You don't know $\theta$, so predict with every possible $\theta$ and average, weighting each by how plausible the data made it.
>
> **Example.** $y$ successes in $n$ trials with a flat prior give $\theta\mid y\sim\mathrm{Beta}(y+1, n-y+1)$. For one more trial, $\Pr(\tilde y=1\mid y)=\mathrm E(\theta\mid y)=\frac{y+1}{n+2}$. With 7 successes in 10 trials that is $8/12=0.67$, a little closer to one half than the raw 0.70, because we aren't sure of $\theta$.
>
> **In general.** $p(\tilde y\mid y)=\int p(\tilde y\mid\theta)p(\theta\mid y)d\theta$ says the same thing in symbols.
>
> **Trick.** If you have draws from the posterior, skip the integral. Draw $\theta$, then draw $\tilde y$ given that $\theta$. The $\tilde y$ values are draws from the predictive distribution.

Both answers are illustrations taken from `SKILL.md`. Nobody has benchmarked the skill; see [Checks and limits](#checks-and-limits).

## How it explains

`SKILL.md` gives the agent seven habits, each with its reason:

1. Say where a step sits before doing it. Every Bayesian analysis builds a model, conditions on the data and checks the result.
2. Start from the smallest example that shows the idea. A parameter with two possible values comes before a conjugate pair, which comes before a grid, a hierarchical model and MCMC.
3. Keep one notation for the whole conversation, or switch to the learner's if their course uses another.
4. Lay out a derivation as goal, starting model, plan, numbered steps, result, a reading in plain words and a check. Each step is one operation.
5. Introduce a distribution before using it: what it describes, where it lives, its mean and variance, and why it appears here.
6. Name the trick. The skill lists twenty, among them dropping constants to recognise a kernel, reading a prior as pseudo-data, and simulating where you would otherwise integrate.
7. Cut filler, and never cut a step.

## Try it

The skill loads by itself when a Bayesian question comes up.

| What you want | What to ask |
|---|---|
| A concept | `What is a posterior predictive distribution?` |
| A full derivation | `Derive the posterior for a normal mean with known variance. Show every step and why.` |
| One line explained again | `I'm lost where the binomial coefficient disappears. Explain only that step.` |
| A chapter, one idea at a time | `Teach me hierarchical models step by step. I'll say "next".` |
| An interpretation | `My 95% posterior interval for the effect is [-2, 14]. What can I say?` |

## What's inside

| File | Contents |
|---|---|
| [`SKILL.md`](SKILL.md) | The method: the rules for explaining, the notation, the twenty moves and the derivation format |
| [`references/topic-playbook.md`](references/topic-playbook.md) | 65 topics from Bayes' rule to Dirichlet processes, each with an opening example, the key formula, a reading in plain words, a trick and a common trap |
| [`references/derivations.md`](references/derivations.md) | 14 derivations written out step by step, from the beta-binomial posterior to Gaussian-process prediction |
| [`references/distributions.md`](references/distributions.md) | Introduction cards for 21 distributions, conjugate pairs read as pseudo-data, kernels to recognise and a recipe for drawing from each |
| [`references/examples.md`](references/examples.md) | About 40 small examples with their numbers and what each one teaches |
| [`references/confusions.md`](references/confusions.md) | 72 common misunderstandings with a short fix for each |

The agent reads `SKILL.md` when the skill triggers and opens a reference file only when the topic needs it. `dist/` holds the same files packaged as one `.skill` archive for upload.

The playbook follows the order of a first graduate course: foundations, one-parameter models, several parameters, large-sample results and the link to classical statistics, hierarchical models, model checking and comparison, data collection and decisions, computation (Gibbs, Metropolis, HMC, EM, variational methods), then regression, generalised linear models, Gaussian processes, mixtures and Dirichlet processes.

## A derivation in the skill's format

<details>
<summary>Posterior for a proportion (beta prior, binomial data)</summary>

**Goal.** Find $p(\theta\mid y)$: what we believe about a success probability $\theta$ after seeing $y$ successes in $n$ trials.

**Start.** Data model $y\mid\theta\sim\mathrm{Bin}(n,\theta)$, so $p(y\mid\theta)=\binom{n}{y}\theta^y(1-\theta)^{n-y}$. Prior $\theta\sim\mathrm{Beta}(\alpha,\beta)$, so $p(\theta)=c\theta^{\alpha-1}(1-\theta)^{\beta-1}$ where $c$ is a constant.

**Plan.** Multiply prior by likelihood, keep only what depends on $\theta$, and recognise the shape.

**Steps.**

1. *Bayes' rule.* $p(\theta\mid y)\propto p(\theta)p(y\mid\theta)$.
   Why: the denominator $p(y)$ has no $\theta$ in it, so it only rescales.
2. *Substitute.* $p(\theta\mid y)\propto c\theta^{\alpha-1}(1-\theta)^{\beta-1}\times\binom{n}{y}\theta^y(1-\theta)^{n-y}$.
3. *Drop factors without* $\theta$. $c$ and $\binom{n}{y}$ are numbers once $y$ is observed, so $p(\theta\mid y)\propto\theta^{\alpha-1}(1-\theta)^{\beta-1}\theta^y(1-\theta)^{n-y}$.
   Why allowed: we are describing a curve in $\theta$. Multiplying it by a number doesn't change its shape, and the total area gets fixed at one at the end.
4. *Add exponents.* $p(\theta\mid y)\propto\theta^{\alpha+y-1}(1-\theta)^{\beta+n-y-1}$.
5. *Recognise.* A curve proportional to $\theta^{a-1}(1-\theta)^{b-1}$ on $(0,1)$ is a $\mathrm{Beta}(a,b)$. Here $a=\alpha+y$ and $b=\beta+n-y$.

**Result.** $\theta\mid y\sim\mathrm{Beta}(\alpha+y, \beta+n-y)$.

**In words.** Add the successes to the first parameter and the failures to the second. The prior behaves like earlier data.

**Check.** With no data ($n=0$) the posterior is the prior. With a lot of data the posterior mean $\frac{\alpha+y}{\alpha+\beta+n}$ approaches the observed proportion $y/n$.

</details>

## Installation

### Skills CLI

```bash
npx skills add amirfarahmand0/explain-bayesian-statistics
```

### Claude Code

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/amirfarahmand0/explain-bayesian-statistics.git ~/.claude/skills/explain-bayesian-statistics
```

### Claude apps

Download [`explain-bayesian-statistics.skill`](https://github.com/amirfarahmand0/explain-bayesian-statistics/raw/main/dist/explain-bayesian-statistics.skill) and upload it where you manage skills in Claude's settings.

### Other agents

Copy `SKILL.md` and the `references/` folder into your agent's skills directory. Any agent that reads `SKILL.md` files should be able to use it, though it has only been tried with Claude.

## Checks and limits

The worked numbers and most of the algebra were checked by computation with NumPy and SciPy. Two items were written from the standard results without being run: the HMC algorithm and the DIC formula.

There is no evaluation suite yet, so the claim that explanations get clearer rests on use and on the example above.

The skill covers the material of a first graduate course in Bayesian statistics, in English. It shapes how an agent explains. It won't fit your model or debug your Stan program.

## Credits

The order of topics, the running examples (eight schools, rat tumours, the bioassay experiment) and most of the teaching moves come from Gelman, Carlin, Stern, Dunson, Vehtari and Rubin, [*Bayesian Data Analysis*](https://sites.stat.columbia.edu/gelman/book), third edition. The explanations here are written from scratch and nothing is quoted from the book. If you are learning this subject, read the book: the authors offer the PDF for non-commercial use on that page.

## Contributing

The most useful report is an explanation that didn't work. Open an issue with the question you asked and the answer you got. Corrections to formulas and new entries for `references/confusions.md` are welcome as pull requests.

## License

[MIT](LICENSE)
