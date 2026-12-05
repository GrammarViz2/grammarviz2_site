---
title: "Time series anomaly detection using CLI"
weight: 2
pagekind: "tutorial"
summary: "Discover anomalous time series patterns using the GrammarViz 3.0 command line interface"
labels:
  - tutorial
---
## 1. Introduction

> All transcripts below were captured with GrammarViz 3.0.7. As in the [getting-started steps]({{< ref "/" >}}#getting-started) on the front page, the commands run in a directory that holds `grammarviz2-3.0.7-jar-with-dependencies.jar` from the [3.0.7 release](https://github.com/GrammarViz2/grammarviz2_src/releases/tag/v3.0.7) and the data file [`ecg0606_1.csv`](https://github.com/GrammarViz2/grammarviz2_src/raw/v3.0.7/data/ecg0606_1.csv). `mvn -Psingle package` in [the source]({{< param github >}}) builds the same jar under `target/`. Timings and the HOT SAX and RRA distance-call counts vary from run to run.

In this module we discuss anomaly detection in the QTDB 0606 ECG dataset. The database record can be downloaded from the [PhysioNet QT Database](https://physionet.org/content/qtdb/1.0.0/) and converted into text format with

```bash
rdsamp -r sele0606 -f 120.000 -l 60.000 -p -c | sed -n '701,3000p' >0606.csv
```

(assuming `rdsamp` from the [WFDB toolkit](https://physionet.org/content/wfdb/) is installed on your system). We use the second column of this file; a ready-made copy ships with GrammarViz as `data/ecg0606_1.csv` ([download](https://github.com/GrammarViz2/grammarviz2_src/raw/v3.0.7/data/ecg0606_1.csv)). This is our dataset overview:

{{< fig src="qtdb0606.png" w="800" alt="Overview plot of the 2,299-point QTDB 0606 ECG excerpt" >}}

We know that the third heartbeat of this dataset contains the true anomaly, as discussed in the [HOT SAX paper by Eamonn Keogh, Jessica Lin, and Ada Fu](https://www.cs.ucr.edu/~eamonn/HOT%20SAX%20%20long-ver.pdf). Note that the authors were specifically interested in finding anomalies *shorter* than a regular heartbeat, following a suggestion by a domain expert: "_...We conferred with cardiologist, Dr. Helga Van Herle M.D., who informed us that heart irregularities can sometimes manifest themselves at scales significantly shorter than a single heartbeat..._" Figure 13 of the paper further explains the nature of this anomaly:

{{< fig src="demo-ecg0606_cluster.png" w="400" alt="Figure 13 from the HOT SAX paper: the anomalous third heartbeat contrasted with normal beats" >}}

## 2. Running the anomaly discovery CLI

By default, the GrammarViz jar launches the GUI; the CLI lives in a separate class. Running it without parameters prints the usage help:

```text
$ java -cp grammarviz2-3.0.7-jar-with-dependencies.jar net.seninp.grammarviz.GrammarVizAnomaly
Usage: <main class> [options]
  Options:
    --algorithm, -alg
      The algorithm to use
      Default: RRA
      Possible Values: [BRUTEFORCE, HOTSAX, RRA, RRAPRUNED, RRASAMPLED, EXPERIMENT]
    --alphabet_size, -a
      SAX alphabet size
      Default: 4
    --bounds, -b
      RRASAMPLED grid boundaries (Wmin Wmax Wstep Pmin Pmax Pstep Amin Amax
      Astep)
      Default: 10 100 10 10 50 10 2 12 2
    --data, -i
      The input file name
    --discords_num, -n
      The number of discords to report
      Default: 5
    --gi, -g
      GI algorithm to use
      Default: Sequitur
      Possible Values: [Sequitur, RePair]
    --help, -h

    --output, -o
      The output file prefix
      Default: <empty string>
    --span_cache_mb
      RRA span-cache memory budget in MiB (0 disables the cache; results are
      identical for every value)
      Default: 256.0
    --strategy
      Numerosity reduction strategy
      Default: EXACT
      Possible Values: [NONE, EXACT, MINDIST]
    --subsample
      RRASAMPLED subsampling fraction (0.0 - 1.0) for longer time series
      Default: NaN
    --threshold
      Normalization threshold
      Default: 0.01
    --window_size, -w
      Sliding window size
      Default: 170
    --word_size, -p
      PAA word size
      Default: 4
```

The essential parameters are the input file (`-i`), the discord discovery algorithm (`-alg`), the number of discords to report (`-n`), the optional output file prefix (`-o`, see section 3), the GI algorithm switch (`-g`), and the SAX transform parameters: sliding window size (`-w`), PAA size (`-p`), alphabet size (`-a`), and the z-normalization threshold (`--threshold`). `--span_cache_mb` caps the memory RRA uses to cache z-normalized grammar spans; it changes speed, not results.

### 2.1. Brute-force discord discovery

Let's find discords in our dataset using the brute-force search — every subsequence compared against every other:

```text
$ java -cp grammarviz2-3.0.7-jar-with-dependencies.jar \
    net.seninp.grammarviz.GrammarVizAnomaly -alg BRUTEFORCE -i ecg0606_1.csv -w 100

GrammarViz2 CLI anomaly discovery
parameters:
 input file:                  ecg0606_1.csv
 output files prefix:
 Algorithm implementation:    BRUTEFORCE
 Num. of discords to report:  5
 SAX sliding window size:     100

... INFO net.seninp.grammarviz.GrammarVizAnomaly -- Reading data ...
... INFO net.seninp.grammarviz.GrammarVizAnomaly -- read 2299 points from ecg0606_1.csv
... INFO net.seninp.grammarviz.GrammarVizAnomaly -- running brute force algorithm...
...
discord #0 "#0", at 430 distance to closest neighbor: 5.279080006170648, ... distance calls: 4412100
discord #1 "#1", at 318 distance to closest neighbor: 4.175756357304875, ... distance calls: 4013901
discord #2 "#2", at 2080 distance to closest neighbor: 2.3929983241637354, ... distance calls: 3789789
discord #3 "#3", at 25 distance to closest neighbor: 2.3755413245159973, ... distance calls: 3388430
discord #4 "#4", at 1198 distance to closest neighbor: 2.064930309436058, ... distance calls: 3133355

5 discords found in 0d0h0m4s313ms
```

As shown, the best discord is found at position 430 — at the cost of about 18.7 million distance computations:

{{< fig src="ecg0606_brute_force100.png" w="800" alt="ECG series with the best brute-force discord at position 430 highlighted in red" >}}

### 2.2. HOT SAX discord discovery

Now let's use the [HOT SAX](https://www.cs.ucr.edu/~eamonn/discords/) algorithm, which prunes the search using SAX-word frequencies:

```text
$ java -cp grammarviz2-3.0.7-jar-with-dependencies.jar \
    net.seninp.grammarviz.GrammarVizAnomaly -alg HOTSAX -i ecg0606_1.csv -w 100 -p 3 -a 3 --strategy NONE

...
discord #0 "acc", at 430 distance to closest neighbor: 5.279080006170648, ... distance calls: 104629
discord #1 "cab", at 318 distance to closest neighbor: 4.175756357304875, ... distance calls: 119686
discord #2 "caa", at 2080 distance to closest neighbor: 2.3929983241637354, ... distance calls: 127036
discord #3 "cab", at 25 distance to closest neighbor: 2.3755413245159973, ... distance calls: 119378
discord #4 "cab", at 1198 distance to closest neighbor: 2.064930309436058, ... distance calls: 137217

5 discords found in 0d0h0m0s96ms
```

Since HOT SAX is an exact algorithm, it finds precisely the same discords as brute force, with about 31× fewer distance calls (607,946 against 18,737,575 in this run; the ratio stays near 31× from run to run). In this run it was also about 45× faster; the speed-up varies more between runs.

### 2.3. Rare Rule Anomaly (RRA) discord discovery

Now let's use our proposed algorithm, which ranks the subsequences that correspond to *rarely used grammar rules*:

```text
$ java -cp grammarviz2-3.0.7-jar-with-dependencies.jar \
    net.seninp.grammarviz.GrammarVizAnomaly -alg RRA -i ecg0606_1.csv -w 100 -p 3 -a 3

...
... INFO net.seninp.grammarviz.GrammarVizAnomaly -- 33 Sequitur rules inferred in 0d0h0m0s16ms
...
discord #0 "pos,calls,len,rule 417 1169 109 8", at 417 distance to closest neighbor: 0.12040929130766632, ... distance calls: 1169
discord #1 "pos,calls,len,rule 1809 783 208 25", at 1809 distance to closest neighbor: 0.09274217265342169, ... distance calls: 783
discord #2 "pos,calls,len,rule 27 651 222 2", at 27 distance to closest neighbor: 0.09187429531381004, ... distance calls: 651
discord #3 "pos,calls,len,rule 526 643 231 11", at 526 distance to closest neighbor: 0.08975407632177715, ... distance calls: 643
discord #4 "pos,calls,len,rule 1202 808 120 29", at 1202 distance to closest neighbor: 0.08975407632177715, ... distance calls: 808

5 discords found in 0d0h0m0s79ms
```

RRA needs far fewer distance calls still (about 600 to 1,200 per discord; 643 to 1,169 in this run), and its best discord (position 417, length 109) approximately coincides with the true anomaly. Note also the *variable lengths* of the reported discords, from 109 to 231 points; neither brute force nor HOT SAX can do that. (The NN distances are not comparable to §2.1/§2.2: RRA normalizes distances by the subsequence length.)

{{< fig src="ecg0606_RRA.png" w="800" alt="ECG series with the best RRA discord highlighted; it overlaps the true anomaly" >}}

The remaining RRA discords, however, differ from the brute-force and HOT SAX results — an issue we address below.

### 2.4. Wall-clock scaling: RRA vs HOT-SAX

The CLI examples above compare **distance-call counts** on ecg0606 (2,299 points). That metric shows search efficiency, but users also care about **end-to-end wall time**, which for RRA includes parallel SAX, RePair, and interval construction. The pinned benchmark uses GrammarViz **3.0.6** / jmotif-sax **2.0.3**, one discord (`k = 1`), `seed = 0`, numerosity **NONE**, and z-normalization threshold **0.01**. **Latest numbers are regenerated in the [jmotif-conformance README](https://github.com/jMotif/jmotif-conformance#rra-vs-hot-sax-wall-clock-benchmark)** (`./scripts/bench_rra_hotsax.sh --update-readme`); ratios below **1.0×** mean RRA was faster on that row.

In the current tables HOT-SAX has the lower wall-clock on every row: about 3–4× lower on ecg0606 and on the 15k-point chfdbchf15, within about 10% at 50k points, and about 2× lower at 100k points. Distance-call counts still favor RRA (§2.2–§2.3). With jmotif-sax 2.0.2 the long rows went the other way (RRA was 2.7–4.3× faster from 50k points up); jmotif-sax 2.0.3 made each HOT-SAX distance about 3× cheaper.

**What drives the result.** HOT-SAX uses SAX-word frequencies to prune the sliding-window search but still walks the word index over the full series. RRA builds a RePair grammar and searches grammar-derived intervals: variable-length candidates whose count shrinks when the SAX string compresses well. On short series the upfront grammar work is not amortized. On long series the smaller candidate set narrows the gap, but with HOT-SAX's cheaper distances it no longer closes it in this benchmark. The outcome depends on `(window, PAA, alphabet)`, the hardware, and how repetitive the discretized series is.

**Caveats (read before comparing numbers):**

- **Not a conformance claim.** These tables measure **speed**, not agreement on the top discord span. [jmotif-conformance](https://github.com/jMotif/jmotif-conformance) tier-B RRA checks **region overlap** on ecg0606 because grammar-rule intervals legitimately differ in exact boundaries across implementations.
- **NN distances are not comparable** between HOT-SAX (fixed window, z-normalized subsequence distance) and RRA (length-normalized distance on grammar spans) — compare wall time and rank, not the printed `nn` values.
- **Avoid exact periodic tiling** of a short excerpt (e.g. repeating ecg0606 verbatim). HOT-SAX can degenerate (very long run, zero discords reported) when every cycle is an exact clone; the benchmark's 50k/100k rows tile **chfdbchf15** with a tiny per-cycle drift instead.
- **Top positions may differ** on long tiled runs even when both algorithms find a valid discord — different search spaces, not necessarily a bug.

For reproducibility and the full benchmark tables, see the [conformance README](https://github.com/jMotif/jmotif-conformance#rra-vs-hot-sax-wall-clock-benchmark) (regenerate with `./scripts/bench_rra_hotsax.sh --update-readme`).

## 3. Auxiliary files

If we add an output prefix via `-o`, the CLI writes two files whose names start with the prefix:

```text
$ java -cp grammarviz2-3.0.7-jar-with-dependencies.jar \
    net.seninp.grammarviz.GrammarVizAnomaly -alg RRA -i ecg0606_1.csv -w 100 -p 3 -a 3 -o ecg0606
```

This run produces `ecg0606_distances.txt` and `ecg0606_coverage.txt`.

### 3.1. The distances file

`ecg0606_distances.txt` has three columns: the time series position, the distance to the closest non-self match, and the subsequence length:

```text
$ head -3 ecg0606_distances.txt
0,0.4839679741470506,126.0
1,0.0,0.0
2,0.0,0.0
```

Using this file we can visually inspect how the RRA discord ranks among all rule-covered subsequences. Here is the [R](https://cran.r-project.org/) code we use (you will need the [ggplot2](https://ggplot2.tidyverse.org/) and Cairo packages):

```r
library(ggplot2)
library(Cairo)
data = read.csv(file = "ecg0606_1.csv", header = F, sep = ",")
distances = read.csv(file = "ecg0606_distances.txt", header = F, sep = ",")
df = data.frame(time = c(1:length(data$V1)), value = distances$V2, width = distances$V3)
(pd <- ggplot(df, aes(time, value)) + geom_line(color = "red") + theme_bw() +
  ggtitle("Non-self distance to the nearest neighbor among subsequences corresponding to Sequitur rules") +
  theme(plot.title = element_text(size = rel(1.5)), axis.title.x = element_blank(), axis.title.y = element_blank(),
        axis.ticks.y = element_blank(), axis.text.y = element_blank())
)
CairoPNG(file = "ecg0606_distances.png", width = 800, height = 200, pointsize = 12, bg = "white")
print(pd)
dev.off()
```

which produces the next figure:

{{< fig src="ecg0606_distances.png" w="800" alt="Nearest-neighbor distance curve over the ECG series; the spike marks the top discord" >}}

### 3.2. The coverage file

`ecg0606_coverage.txt` is a single-column file with exactly as many lines as the input has points; it holds the **rule density curve** — for each point, the number of grammar rules whose subsequences cover it. Here is how to visualize it in R:

```r
density = read.csv(file = "ecg0606_coverage.txt", header = F, sep = ",")
density_df = data.frame(time = c(1:length(density$V1)), value = density$V1)
shade <- rbind(c(0,0), density_df, c(2299,0))
names(shade) <- c("x","y")
(pc <- ggplot(density_df, aes(x = time, y = value)) +
  geom_line(col = "cyan2") + theme_bw() +
  geom_polygon(data = shade, aes(x, y), fill = "cyan", alpha = 0.5) +
  ggtitle("Sequitur rules density for (w=100,p=3,a=3)") +
  theme(plot.title = element_text(size = rel(1.5)), axis.title.x = element_blank(),
        axis.title.y = element_blank(), axis.ticks.y = element_blank(), axis.text.y = element_blank()))
CairoPNG(file = "ecg0606_density1.png",
         width = 800, height = 200, pointsize = 12, bg = "white")
print(pc)
dev.off()
```

{{< fig src="ecg0606_density1.png" w="800" alt="Rule density curve for w=100, PAA 3, alphabet 3 — the anomaly is not clearly visible" >}}

As shown above, at this coarse discretization the rule density curve does *not* identify the anomaly clearly. This is typical density-curve behavior when the SAX approximation is loose — consider the figure below, which shows that the parameter region where the density curve successfully finds this anomaly is about half the size of the region where RRA succeeds:

{{< fig src="ecg0606_areas.png" w="800" alt="Parameter-space comparison: the region of successful discovery is about twice as large for RRA as for the density curve" >}}

If we increase the PAA and alphabet sizes from 3 to 5 and set the numerosity reduction strategy to NONE, the situation improves: most RRA discords now coincide with those reported by brute force and HOT SAX, and, away from the series ends, the rule density curve has its lowest point inside the true anomaly:

```text
$ java -cp grammarviz2-3.0.7-jar-with-dependencies.jar \
    net.seninp.grammarviz.GrammarVizAnomaly -alg RRA -i ecg0606_1.csv -w 100 -p 5 -a 5 --strategy NONE -o ecg0606_p5a5

...
... INFO net.seninp.grammarviz.GrammarVizAnomaly -- 257 Sequitur rules inferred in 0d0h0m0s33ms
...
discord #0 "pos,calls,len,rule 430 15176 101 68", at 430 distance to closest neighbor: 0.06262134977716174, ... distance calls: 15176
discord #1 "pos,calls,len,rule 316 12803 101 54", at 316 distance to closest neighbor: 0.03448338808657879, ... distance calls: 12803
discord #2 "pos,calls,len,rule 24 14169 101 5", at 24 distance to closest neighbor: 0.032198131031693035, ... distance calls: 14169
discord #3 "pos,calls,len,rule 2082 16769 101 144", at 2082 distance to closest neighbor: 0.030021038948161417, ... distance calls: 16769
discord #4 "pos,calls,len,rule 1498 22564 101 184", at 1498 distance to closest neighbor: 0.021162714061307847, ... distance calls: 22564

5 discords found in 0d0h0m0s175ms
```

The `-o ecg0606_p5a5` prefix keeps this run's files apart from the first run's: it writes `ecg0606_p5a5_distances.txt` and `ecg0606_p5a5_coverage.txt`. The same R code as in §3.2, pointed at the new coverage file, draws its rule density curve:

```r
density = read.csv(file = "ecg0606_p5a5_coverage.txt", header = F, sep = ",")
density_df = data.frame(time = c(1:length(density$V1)), value = density$V1)
shade <- rbind(c(0,0), density_df, c(2299,0))
names(shade) <- c("x","y")
(pc <- ggplot(density_df, aes(x = time, y = value)) +
  geom_line(col = "cyan2") + theme_bw() +
  geom_polygon(data = shade, aes(x, y), fill = "cyan", alpha = 0.5) +
  ggtitle("Sequitur rules density for (w=100,p=5,a=5)") +
  theme(plot.title = element_text(size = rel(1.5)), axis.title.x = element_blank(),
        axis.title.y = element_blank(), axis.ticks.y = element_blank(), axis.text.y = element_blank()))
CairoPNG(file = "ecg0606_density2.png",
         width = 800, height = 200, pointsize = 12, bg = "white")
print(pc)
dev.off()
```

{{< fig src="ecg0606_density2.png" w="800" alt="Rule density curve for w=100, PAA 5, alphabet 5 — its lowest point away from the series ends falls inside the anomaly" >}}

The dip is shallow. Between positions 100 and 2,199 (away from the ends, where fewer windows overlap) the curve falls below 43 rules only at positions 474 to 498, with a low of 40, inside the best RRA discord (position 430, length 101); elsewhere it stays at 43 or above, with a mean of 59. The density curve marks this anomaly, but by a small margin.

## 4. Discussion

We discussed two grammar-based ways to discover time series anomalies (discords): the Rare Rule Anomaly (RRA) algorithm and the rule density curve. RRA reports discords of **variable length** and computes far fewer distances than HOT-SAX. In wall-clock, HOT-SAX is faster on every series of the current benchmark (§2.4): jmotif-sax 2.0.3 made its distance about 3× cheaper, while with earlier releases RRA was several times faster from about 50k points. Brute force remains the correctness baseline but is impractical at scale.

We have also shown that the degree of approximation is crucial for both RRA and the rule density curve: a discretization that is too coarse blurs the anomaly, and a modest increase in PAA and alphabet sizes brings the grammar-based results in line with the exact algorithms.

## 5. Combining all three plots into one figure

The figure below stacks three views of the `-w 100 -p 5 -a 5 --strategy NONE -o ecg0606_p5a5` run from §3.2: the series with its best RRA discord (position 430, length 101) in red, the nearest-neighbor distances from `ecg0606_p5a5_distances.txt`, and the rule density from `ecg0606_p5a5_coverage.txt`. The R code follows the figure.

{{< fig src="ecg0606_three_plots.png" w="800" alt="Three stacked panels: the ECG series with the RRA discord, the nearest-neighbor distance curve, and the rule density curve" >}}

```r
require(Cairo)
require(ggplot2)
require(grid)
require(gridExtra)

data = read.csv(file = "ecg0606_1.csv", header = F, sep = ",")
df = data.frame(time = c(1:length(data$V1)), value = data$V1)
(p <- ggplot(df, aes(time, value)) + geom_line(lwd = 0.65, color = "blue1") +
  ggtitle("Dataset ECG qtdb 0606 [701-3000] and the best RRA discord") +
  theme(plot.title = element_text(size = rel(1.5)), axis.title.x = element_blank(), axis.title.y = element_blank(),
        axis.ticks.y = element_blank(), axis.text.y = element_blank())
)
# discord #0 of the p=5, a=5 run: position 430 (0-based), length 101 -> rows 431..531
red_line = df[431:(431+100),]
p = p + geom_line(data = red_line, col = "red", lwd = 1.6)

distances = read.csv(file = "ecg0606_p5a5_distances.txt", header = F, sep = ",")
df = data.frame(time = c(1:length(data$V1)), value = distances$V2, width = distances$V3)
pd <- ggplot(df, aes(time, value)) + geom_line(color = "red") + theme_bw() +
  ggtitle("Non-self distance to the nearest neighbor among subsequences corresponding to Sequitur rules") +
  theme(plot.title = element_text(size = rel(1.5)), axis.title.x = element_blank(), axis.title.y = element_blank(),
        axis.ticks.y = element_blank(), axis.text.y = element_blank())

density = read.csv(file = "ecg0606_p5a5_coverage.txt", header = F, sep = ",")
density_df = data.frame(time = c(1:length(density$V1)), value = density$V1)
shade <- rbind(c(0,0), density_df, c(2299,0))
names(shade) <- c("x","y")
pc <- ggplot(density_df, aes(x = time, y = value)) +
  geom_line(col = "cyan2") + theme_bw() +
  geom_polygon(data = shade, aes(x, y), fill = "cyan", alpha = 0.5) +
  ggtitle("Sequitur rules density for ECG qtdb 0606 (w=100,p=5,a=5)") +
  theme(plot.title = element_text(size = rel(1.5)), axis.title.x = element_blank(),
        axis.title.y = element_blank(), axis.ticks.y = element_blank(), axis.text.y = element_blank())

CairoPNG(file = "ecg0606_three_plots.png", width = 800, height = 600, pointsize = 12, bg = "white")
grid.arrange(p, pd, pc, ncol = 1)
dev.off()
```
