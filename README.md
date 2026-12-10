# Problem-Set-2-Econ_3916_PS2
# PS2: The Survey That Wasn't Random

## Objective

I simulated a satisfaction survey with a known true answer to show how nonresponse bias produces a large, statistically significant gap that the data cannot support as a real improvement.

## Methodology

- I simulated two populations of 50,000 users (before and after a redesign) with a latent satisfaction score, a 1–5 rating, engagement, and whether the user had a support ticket. The true improvement is set at 0.10 points.
- I added a response mechanism where the chance of answering depends on satisfaction itself, with different settings before and after, to reproduce the PM's inflated gap.
- I wrote a bootstrap loop by hand (2,000 resamples) and compared its mean and median intervals with SciPy's percentile and BCa intervals.
- I checked coverage of the 95% intervals by repeating the survey 40 times on samples of 2,000 users and counting how often the interval contained the true mean.
- I ran a Welch t-test and computed Cohen's d on the respondents.
- I ran a power analysis for the sample size needed to detect a 0.10 point change and the smallest effect detectable at my actual number of respondents.
- With AI (the one phase where it was allowed), I tried inverse-probability weighting to correct the survey mean, and I recorded both prompt versions and the replies in the notebook.

## Key Findings

- **True vs observed:** The true means were 3.291 before and 3.391 after, an improvement of 0.100. The respondents showed 3.592 and 4.309, an apparent gap of 0.717. Response rates fell from 27.5% to 15.3%, so the after group is a more selected, happier set of people.
- **Intervals:** My bootstrap matched SciPy's percentile interval. The 95% intervals were [3.578, 3.607] for the before mean and [4.294, 4.324] for the after mean. For medians, every interval was [4.000, 4.000], and BCa returned `nan`, because the scores are whole numbers.
- **Coverage:** All four coverage checks (before and after, percentile and BCa) came out at 0.000. The intervals are narrow and centred on the respondents' mean, not the true mean, so they are precisely wrong.
- **The test:** Welch t = 66.331, p = 0.000, Cohen's d = 0.879. The result is significant, but the test assumes random sampling, and this sample is not random.
- **Power:** Detecting a 0.10 point change would take 1,223 respondents per group. With 7,638 per group, I could detect an effect as small as d = 0.045, or 0.040 points. More respondents would shrink the interval but would not remove the bias.
- **Weighting attempt:** The AI-written inverse-probability weighting did not recover the truth in either period. For example, in the after group the truth was 2.844, the weighted estimate was 2.942, and the interval [2.935, 2.949] missed it. That code used its own simulated population, not mine, so those numbers do not match my Phase 1 results, and I would rewrite the prompt step by step to get a closer match. Weighting on the covariates also cannot fix a response mechanism that depends on satisfaction itself.
