# CoStar

**Streaming Edge Partitioning with Bounded Vertex Replication and Efficient Stateless Routing**

[Routing code](code/algorithms.py) · [Quick start](#quick-start) · [Figure data](#figure-data)

CoStar assigns each undirected edge to a partition using only the two endpoint IDs and a fixed configuration. The three routing rules differ in how groups of vertices share partitions.

| Method | Python function | Supported partition counts | How it routes an edge |
| --- | --- | --- | --- |
| CoStar | `costar(u, v, p)` | Any positive `p` in the output range | A triangular core gives each pair of distinct groups its own partition. A strip accommodates the remaining partitions. |
| CoStar-Arc | `costar_arc(u, v, x)` | `p = x(2x + 1)` for positive integer `x` | For different rows, the shorter arc fixes the sending row and the sender’s column selects the destination. Within one row, the columns add modulo `x`. |
| CoStar-Line | `costar_line(u, v, q)` | `p = q(q + 1)` for prime `q` | Two distinct points determine a line. When both endpoints map to the same point, their phases select a line deterministically. |

## Quick start

From the repository root, install the [tested dependencies](code/requirements.txt) with Python 3.13.

```sh
cd code
python -m pip install -r requirements.txt
```

Run this example in Python from the `code/` directory. The two lists describe three edges, with edge `i` joining `u[i]` and `v[i]`.

```python
from algorithms import costar, costar_arc, costar_line

u, v = [0, 0, 2], [1, 2, 3]
print(costar(u, v, p=128).tolist())     # [67, 79, 78]
print(costar_arc(u, v, x=4).tolist())   # [25, 26, 4]
print(costar_line(u, v, q=5).tolist())  # [8, 10, 6]
```

Each call takes equal-length sequences of nonnegative integer vertex IDs and returns a NumPy `int32` array of zero-based partition IDs in input order. Keep the partition count and hash configuration fixed across batches of the same stream. The reference implementation uses a label scale of 10 for CoStar and a modular inverse table for CoStar-Line.

## Figure data

The [CSV files](data/) contain the plotted values and annotations for Figures 4–13. Figures 1–3 illustrate the routing rules. For aggregate marks, each file reports the statistic used in the plot. The release excludes raw timing logs and run identifiers.

**Reading Figure 4(b).** Open [the curve data](data/fig04b.csv) and select `p = 128` and `curve = 3` for the median line. Maximum replication falls from 22 with EP2D to 16 with CoStar and 14 with BISP. The vertical axis measures the extra routing time over EP2D on a scale where BISP is 100%. CoStar reaches 20.7% on that scale.

| Figure | Data by panel | How to read the values |
| --- | --- | --- |
| 4 | [a · Maximum replication](data/fig04a.csv) · [b · Routing cost](data/fig04b.csv) | Each group of five points or curves is sorted independently. Index 3 gives the median. Indices are local to each group. |
| 5 | [Cost per copy saved](data/fig05.csv) | Each bar shows CoStar's savings over BISP relative to the same EP2D baseline. This sweep uses the fastest measured run for each implementation. |
| 6 | [a · Replication bound](data/fig06a.csv) · [b · Degree groups](data/fig06b.csv) | Coincident measurements share a row. An empty upper degree limit means 1,024 or more. |
| 7 | [a · Mean replication](data/fig07a.csv) · [b · Joint comparison](data/fig07b.csv) | The bars count graphs with lower maximum replication than shared-hash EP2D, lower load imbalance than BISP, both or neither. |
| 8 | [a · Star graphs](data/fig08a.csv) · [b · Stream windows](data/fig08b.csv) | Each dot in (a) is a paired peak reduction against projective BISP. All 256 dots per setting are included. Panel (b) uses standard BISP. |
| 9 | [a · Sender concentration](data/fig09a.csv) · [b · Wiki-Talk](data/fig09b.csv) | Mean peak load is in thousands of edges. Panel (b) groups CoStar-Arc win rates by the sign of the predicted gain. |
| 10 | [a · Affine coverage](data/fig10a.csv) · [b · Line selection](data/fig10b.csv) | Panel (a) gives the color bands and counts. Panel (b) gives median reductions, wins and losses smaller than 1% for each comparison. |
| 11 | [a · ARM routing time](data/fig11a.csv) · [b · Unit cost](data/fig11b.csv) | B1 and B2 are the two batches. Median rows match the labels in (a). Unit cost measures extra nanoseconds per edge for each copy saved relative to EP2D. |
| 12 | [a · Worker load](data/fig12a.csv) · [b · PageRank](data/fig12b.csv) | Points summarize 12 layouts at each star size. The flags identify points on the frontier line and knees marked with stars. |
| 13 | [a · Three graphs](data/fig13a.csv) · [b · Orkut](data/fig13b.csv) | Stage times are cumulative. Each percentage compares the separate three-run medians for CoStar and BISP at that stage. Orkut at 128 partitions appears in both panels. |

**Notation.** `p` is the number of partitions. `R` and `RF` are maximum and mean vertex replication. `BF` is the ratio of peak to mean partition load, and `S2` is the sum of squared deviations from the mean load. Columns ending in `_pct` use percentages. A negative reduction means the measured value increased. Plot coordinates may carry more precision than printed labels.
