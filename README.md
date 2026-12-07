# Checkout Experiment Analyzer

A web app that answers one real business question with statistics:

> **An online shop tested a new checkout page on half of its visitors for two weeks.
> Should the shop switch to the new page, and how sure can it be?**

This repository is also a course. Every statistics concept below is learned at the
moment the app needs it, and each lesson adds one working page or feature to the app.
At the end, one website holds every concept, each in use.

## What the finished app will do

1. **Data overview** – load the visitor and order data and describe it: typical order value,
   spread, and how variables move together.
2. **Probability lab** – model a single visitor, 1,000 visitors, and the time between orders
   with probability distributions, and compare the models with the real data.
3. **Experiment results** – estimate each page's purchase rate with a confidence interval,
   run a hypothesis test, and report whether the difference is statistically significant.
4. **Test planner** – a sample-size calculator that shows the risk of Type I and Type II errors.
5. **Bayesian view** – start from what past experiments suggest (prior), update with this
   experiment's data (posterior), and report "the probability that the new page is better".
6. **Cause or coincidence** – show why the randomized test supports a cause-and-effect claim,
   and why a plain correlation in other data (for example, coupon users spending more) does not.
7. **Full model** – a multiple regression that explains order value using page version,
   device and time on site together.
8. **Final report** – the answer to the shop's question, with every number traced to a lesson.

## Concepts covered

| Area | Concepts |
| --- | --- |
| Descriptive statistics | Mean / median / mode, variance / standard deviation, correlation / covariance |
| Probability theory | Probability rules, conditional probability, probability distributions, Bernoulli, binomial, uniform, normal, exponential, expectation and variance of a distribution |
| Inferential statistics | Sample vs population, Law of Large Numbers, Central Limit Theorem, hypothesis testing, statistical significance, Type I / Type II error, confidence intervals |
| Bayesian theory | Bayes' theorem, conditional probability, prior probability, posterior probability |
| Causal analysis | Correlation vs causation, confounding variables, randomized experiments |
| Multivariate statistics | Multiple regression, controlling for several variables at once |

## Lesson plan

| # | Step in the project | Problem we hit | Concept that solves it | Piece it adds to the app |
|---|---|---|---|---|
| 0 | Before starting | Why learn this at all? | Why statistics matters | `lessons/00-why-this-matters.md` |
| 1 | Generate and load the shop's data | We need visitors, page versions and arrival times that behave like real ones | Uniform distribution (random assignment) | Data generator + data table page |
| 2 | Describe a typical order | The average order is pulled up by a few very large orders | Mean / median / mode | Summary cards |
| 3 | Describe how much orders vary | Two pages can have the same average but very different orders | Variance / standard deviation | Spread section + histogram |
| 4 | Look at time on site vs order value | Do people who stay longer spend more? | Covariance / correlation | Scatter plot with correlation value |
| 5 | Count buyers by device | What share of visitors buy, and what share are mobile buyers? | Probability rules | Probability table |
| 6 | Compare mobile and desktop | "Mobile visitors buy less" needs a precise meaning | Conditional probability | Conditional probability table |
| 7 | Model one visitor | One visitor either buys or does not | Probability distributions, Bernoulli distribution | Probability lab: single visitor |
| 8 | Model 1,000 visitors | Is 58 buyers out of 1,000 surprising? | Binomial distribution, expectation and variance | Probability lab: binomial chart |
| 9 | Plan staff for order handling | How long until the next order arrives? | Exponential distribution | Probability lab: waiting-time chart |
| 10 | Model order values and averages | Many statistics tools assume a bell shape | Normal distribution | Probability lab: normal chart |
| 11 | Ask what two weeks tell us about the future | We only saw some visitors, not all future ones | Sample vs population | Sample vs population explainer |
| 12 | Watch the estimate settle | Does more data make the estimate reliable, and why is it bell-shaped? | Law of Large Numbers, Central Limit Theorem | Live simulation page |
| 13 | Report each page's purchase rate | A single number hides how uncertain it is | Confidence intervals | Results page with intervals |
| 14 | Decide if the new page is better | Is the difference real or just random variation? | Hypothesis testing, statistical significance | Hypothesis test + p-value |
| 15 | Plan the next experiment | We can be wrong in two different ways | Type I / Type II error | Sample-size calculator |
| 16 | Use past experience | Most past page changes did not help; this should count | Bayes' theorem, conditional probability | Bayes calculator |
| 17 | Report "how likely is B better?" | A p-value does not answer that question | Prior and posterior probability | Bayesian results page |
| 18 | Check a claim from marketing | "Coupon users spend more, so coupons cause more spending" | Causal analysis | Cause or coincidence page |
| 19 | Explain order value fully | Page, device and time on site all affect spending at once | Multivariate statistics (multiple regression) | Full model page |
| 20 | Answer the shop's question | Put everything together | Review of all concepts | Final report page |

## Progress

- [x] Lesson 0 – Why this matters
- [ ] Lessons 1–4 – Section 1: Describe the data
- [ ] Lessons 5–10 – Section 2: Probability
- [ ] Lessons 11–15 – Section 3: From sample to decision
- [ ] Lessons 16–17 – Section 4: Bayesian view
- [ ] Lessons 18–19 – Section 5: Causes and many variables
- [ ] Lesson 20 – Final report

## Stack

To be chosen before Lesson 1 and recorded here.

## Repository layout

```
lessons/   notes for each lesson
```

More folders are added as the app is built.
