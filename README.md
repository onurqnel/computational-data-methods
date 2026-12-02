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


## License

Code is released under the [MIT License](LICENSE). Files in `docs/course-material/` are not covered by it.
