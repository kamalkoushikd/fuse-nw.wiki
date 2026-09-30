# benchmark figure stats

## fuse (N=100)

- mean: 2533.3 MB/s
- stdev: 82.9 MB/s
- 95% CI of the mean: [2517.1, 2549.6] MB/s
- min / median / max: 2366.9 / 2533.1 / 2721.7 MB/s
- coefficient of variation: 3.3%

## QUIC/HTTP3 (N=100)

- mean: 760.6 MB/s
- stdev: 15.4 MB/s
- 95% CI of the mean: [757.6, 763.6] MB/s
- min / median / max: 702.6 / 760.6 / 794.4 MB/s
- coefficient of variation: 2.0%

fuse mean / QUIC mean = 3.331x

fuse retransmits vs throughput: Pearson r = -0.069 (mean 8018, min 4213, max 12009)

## Statistical significance (fuse vs QUIC throughput)

- Welch's t-test (unequal variance): t=210.20, df=105.8, p=1.608e-140
- Mann-Whitney U (non-parametric, no normality assumption): U=10000.0, p=2.560e-34
- Cohen's d (effect size, pooled sd): 29.73

