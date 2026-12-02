# Computational Data Methods

Ten hands-on Python labs covering the core of an entry-level data/software toolkit: algorithm analysis, numerical pitfalls, testing, classic machine learning (classification and clustering), NLP, image processing and visualization.

Built individually for **COIS1400** (Trent University, Winter 2025, Dr. Sabine McConnell). Every lab is a small, runnable script with the reasoning written next to the code, and the repo is organized so that each topic can be run on its own.

## What this shows

| Skill | Evidence in this repo |
|---|---|
| **Machine learning with scikit-learn** | Decision tree and k-NN classifiers on Iris with a 67/33 train/test split, evaluated with precision/recall/F1 and confusion matrices ([`labs/classification`](labs/classification)). |
| **Unsupervised learning** | k-means with the elbow method to choose *k*, on standardized features ([`labs/clustering`](labs/clustering)). |
| **Data preprocessing** | Feature scaling for distance-based models, fitting the scaler on training data only so no test information leaks ([`knn.py`](labs/classification/knn.py)). |
| **Algorithm analysis and benchmarking** | O(n³) matrix multiplication timed and memory-profiled; `numpy.sort` quicksort/mergesort/heapsort timed on 100,000 integers ([`matrix-multiplication`](labs/matrix-multiplication), [`numpy-benchmarks`](labs/numpy-benchmarks)). |
| **Numerical correctness** | Floating-point drift demonstrated and compared against `decimal` ([`labs/floating-point`](labs/floating-point)). |
| **Testing and debugging** | `unittest` suite covering each branch of a tiered shipping-cost function, plus debugger exercises ([`labs/testing-debugging`](labs/testing-debugging)). |
| **Simulation** | Monte Carlo estimate of π, with seeding and reproducibility ([`labs/monte-carlo`](labs/monte-carlo)). |
| **NLP** | Tokenization, stop-word filtering and word-frequency analysis of Shakespeare's *Macbeth* with NLTK ([`labs/nlp`](labs/nlp)). |
| **Image processing and visualization** | Per-pixel grayscale and inversion with NumPy; scatter, pie, histogram and subplot figures with Matplotlib ([`image-processing`](labs/image-processing), [`visualizations`](labs/visualizations)). |

## Results

Numbers below come from runs I did while preparing this repo, or from the saved outputs in each lab folder.

- **Monte Carlo π:** accuracy improves with sample size. 1,000,000 points gave 3.143692 (error ≈ 0.0021); 10,000,000 gave 3.1410756 (error ≈ 0.0005). Error shrinks roughly as 1/√n, so 10× more samples buys only ~3× more accuracy ([`part2_output.txt`](labs/monte-carlo/part2_output.txt)).
- **Floating point:** adding 0.1 ten thousand times gives 1000.0000000001588, an error of 1.6 × 10⁻¹⁰. The same loop with `decimal` has an error of about 2 × 10⁻²² ([`floating_point.py`](labs/floating-point/floating_point.py)).
- **Classification (Iris, 50 held-out samples):** k-NN scored 98% accuracy and the decision tree 94% in my verification run. The split is unseeded, so scores vary slightly between runs and have reached 100% for k-NN.
- **Clustering:** within-cluster error falls from about 600 at k=1 to about 222 at k=2 and 140 at k=3, then flattens. That is the elbow that supports k=2 or 3.
- **Tests:** 6 unit tests, all passing.

<p>
  <img src="labs/clustering/elbow_method.png" alt="Elbow method plot" width="48%">
  <img src="labs/clustering/clusters_k2_k3.png" alt="k-means clusters for k=2 and k=3" width="48%">
</p>
<p>
  <img src="labs/image-processing/flower_gray.png" alt="Grayscale flower" width="32%">
  <img src="labs/image-processing/flower_inverse.png" alt="Inverted grayscale flower" width="32%">
  <img src="labs/visualizations/figure_4.png" alt="Iris visualization subplots" width="32%">
</p>

## Run it

Tested on Python 3.11.

```bash
git clone https://github.com/onurqnel/computational-data-methods.git
cd computational-data-methods
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -c "import nltk; [nltk.download(x) for x in ('gutenberg','stopwords','punkt','punkt_tab')]"  # for the NLP lab
```

Each lab runs from its own folder, because some read files by relative path:

```bash
cd labs/classification && python knn.py
cd labs/clustering && python kmeans.py
cd labs/testing-debugging && python -m unittest -v
```

Notes:
- `labs/visualizations/iris_plots.py` downloads the Iris dataset through `pydataset` on first run, so it needs internet access.
- `labs/matrix-multiplication` asks for a matrix size. Use 50 or less: the `@profile` decorator traces every line, and a 100×100 run took about a minute.

## Repository layout

```
labs/                      one folder per topic, each runnable on its own
  classification/            decision tree, k-NN (+ saved output screenshots)
  clustering/                k-means + elbow method
  floating-point/            binary floating-point error vs. decimal
  image-processing/          grayscale and inversion
  matrix-multiplication/     O(n³) runtime and memory profiling
  monte-carlo/               random numbers, estimating π
  nlp/                       word frequency in Macbeth
  numpy-benchmarks/          array statistics and sort timing
  testing-debugging/         unittest suite, debugging exercises
  visualizations/            Matplotlib figures
docs/course-material/      assignment briefs, reference papers, quiz screenshots (not my code)
requirements.txt           Python dependencies
```

## Key technical decisions

- **Scale before k-NN and k-means.** Both rely on distances, so a feature with a larger numeric range would otherwise dominate. The scaler is fit on training data only and then applied to the test set.
- **Hold out a test set.** Models are scored on data they never trained on, so the reported accuracy reflects generalization rather than memorization.
- **Elbow method over guessing *k*.** Plotting SSE for k=1..8 gives a data-driven choice.
- **Seed from the clock for simulations.** Monte Carlo runs use a time-based seed so repeated runs are independent. Fixed seeds (`random.seed(31)`) are used where reproducibility is the point.
- **Grayscale by averaging, luminance documented.** The code averages RGB and keeps the perceptual-luminance formula (0.299R + 0.587G + 0.114B) as a commented alternative, because the eye does not weight channels equally.
- **`decimal` for exact decimal arithmetic.** Binary floats cannot represent 0.1, so errors accumulate; `decimal` is the right tool when decimal exactness matters (such as money).

## My role

Individual coursework: I wrote the lab solutions, ran the experiments, and wrote the analysis in the code comments. The debugging exercises and the shipping-cost function started from instructor-provided or textbook code (the shipping function is marked "Programming Exercise 3-13"); my part there is the fixes and the test suite. The assignment briefs and papers in `docs/course-material/` belong to the course and their authors.

## Limitations and what I'd improve

This is coursework, not production software. Worth knowing:
- Train/test splits are unseeded (no `random_state`), so results shift between runs. Seeding them and adding cross-validation would make results reproducible and more reliable than one 50-sample split.
- `Decimal(0.1)` is built from a float and so inherits its error; `Decimal("0.1")` would be exact. This explains the ~10⁻²² residual in the floating-point lab.
- Timing uses `time.time()` on a single run; `time.perf_counter()` over repeated runs would be more rigorous.
- The scripts are flat and lightly structured; wrapping them in functions with `if __name__ == "__main__":` would make them importable and testable.

## License

Code is released under the [MIT License](LICENSE). Files in `docs/course-material/` are not covered by it.
