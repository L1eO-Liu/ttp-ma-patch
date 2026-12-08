# Travelling Thief Problem — MA patch

The original memetic algorithm evaluated new offspring but discarded the array returned by `np.append()`. As a result, the new solutions never entered the next generation. This patch combines the parents and feasible, unique offspring, then retains the highest-scoring solutions.

It also corrects two local-search functions. They now select the highest-scoring sampled route reversal or packing change. In a test on `a280-n1395` with 100 individuals, 107 generations and seed 0, the original score stayed at **11,369.15**. The patched run reached **27,138.49**. These are net scores for one instance and seed.

## Apply and run

Download [MA_evolution_fix.patch](MA_evolution_fix.patch). In a clean copy of the [team repository at commit `fc57a27`](https://github.com/joldio/Nature-Inspired-TTP/tree/fc57a273b70183d3c2bac905d509d1ef27f49f8e), run the commands below with a Python environment that has NumPy and SciPy. `git apply` adds the code changes, two tests and a more detailed `MA_PATCH.md`.

```sh
git apply /path/to/MA_evolution_fix.patch
python -m unittest discover -s tests -v
python src/pt2/__init__.py src/joeblems/a280_n1395_uncorr-similar-weights_05.ttp \
  --population 100 --generations 107 --seed 0
```

## Paper

The parent–offspring selection follows **Algorithm 6, lines 27–30** of Mei, Li and Yao (2016), *On investigation of interdependence between sub-problems of the Travelling Thief Problem*. Algorithm 5 describes the overall MA loop. [Paper](https://doi.org/10.1007/s00500-014-1487-2)

This patch produces one net-score solution per instance. The competition's time–profit export is a separate step.
