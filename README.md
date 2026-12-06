# Statistics Foundations: Days 1 to 4

A reproducible, hands-on introduction to descriptive statistics, probability distributions, sampling distributions, and the Central Limit Theorem using Python.

## What I did

- **Day 1 — Descriptive statistics:** explored 244 restaurant bills; the mean total bill was **$19.79**.
- **Day 2 — Probability distributions:** simulated 10,000 normal observations; **68.38%** fell within one standard deviation of the mean.
- **Day 3 — Sampling distributions:** generated 1,000 sample means; their standard deviation was **1.80**, close to the theoretical standard error of **1.81**.
- **Day 4 — Sample size and the CLT:** compared sample sizes of 5, 30, and 200; the standard deviation of sample means fell from **4.44** to **0.71**.

## Key findings

1. **Large values pull the average upward.** Total bills were right-skewed: the mean was **$19.79**, above the median of **$17.80**.
2. **Simulation agrees with theory.** For 10 trials with a 50% success probability, the binomial expected value was **5**; the simulated mean was **5.04**.
3. **Larger samples produce more stable averages.** From sample size 5 to 200, the standard deviation of the sample means dropped from **4.44** to **0.71**, and skewness fell from **0.89** to **0.05**.

## The CLT for a product manager

In my experiment, I started with an exponential distribution, where most values were small but some were much larger. I repeatedly took random samples and calculated the average of each sample. As the sample size increased from 5 to 200, the spread of the averages dropped from **4.44 to 0.71**, and their shape became more like a bell, with skewness falling from **0.89 to 0.05**. This shows the Central Limit Theorem: even though the original data was strongly right-skewed, the averages became more symmetric as the samples got larger. For a product metric like conversion rate, using more observations generally gives us a more stable average and makes random fluctuations less likely to mislead us.

## How to run

Keep `tips.csv` in the same folder as the notebook, then run:

```bash
pip install -r requirements.txt
jupyter notebook stats_foundations.ipynb
```

The notebook sets a random seed for reproducible simulations.

## Day 4: Zoomed sample-means figure

![Zoomed sample-means distributions for n = 5, 30, and 200](w1_d4_sample_means_zoomed.png)
