# Exact-Palette Rainbow and Transversal Spanning Universality in Random Hypergraphs

**Author:** Linh V. H. Le (ORCID: [0009-0009-4743-5806](https://orcid.org/0009-0009-4743-5806))  
**Zenodo Archive (Concept DOI):** [https://doi.org/10.5281/zenodo.25432479](https://doi.org/10.5281/zenodo.25432479)  
**Read:** [Overview](OVERVIEW.pdf) · [Research Note](RESEARCH_NOTE.pdf)

## Quick Idea (Overview)

[![Research Overview (page 1)](OVERVIEW-1.png)](OVERVIEW.pdf)
[![Research Overview (page 2)](OVERVIEW-2.png)](OVERVIEW.pdf)

**Download:** [Overview PDF](https://github.com/linh-math-proofs/optimal-palette-and-polylog-rainbow-spanning-universality/raw/main/OVERVIEW.pdf) · [Research Note PDF](https://github.com/linh-math-proofs/optimal-palette-and-polylog-rainbow-spanning-universality/raw/main/RESEARCH_NOTE.pdf) · [Preview PDFs on Zenodo](https://doi.org/10.5281/zenodo.25432479)

For fixed integers k >= 3 and Delta >= 1 and reals lambda > 0 and epsilon > 0, let G G^(k)(n, p(n)) be the binomial random k-uniform hypergraph with p(n) >= min(1, n^(-1/lambda + epsilon)), endowed with independent uniform edge labels U_e in [0, 1] inducing uniform Q-colourings chi_Q(e) = ceil(Q U_e). We prove that asymptotically almost surely, simultaneously for every n-vertex k-graph H with maximum degree at most Delta and 1-density at most lambda and every integer Q >= max(1, e(H)), (G, chi_Q) contains a rainbow spanning copy of H, reaching the exact zero-surplus palette Q = e(H). We also establish spanning transversal universality for independent collections (G_1, ..., G_Q) at the optimal density Q^(-1) n^(-1/lambda + o(1)) and stretched-exponential induced-host pattern universality up to Q <= exp(n^(14 delta_0)), matched by Harris-inequality converses. The self-contained proof combines a component-localized single-log cover-probability inequality, dual vertex-and-colour layered-gadget pre-embedding, and a product swap-bijection Lovasz Local Lemma.

## Repository layout

| path | what |
|---|---|
| [`OVERVIEW.pdf`](OVERVIEW.pdf) / [`OVERVIEW.tex`](OVERVIEW.tex) | Short standalone Overview of the result, obstruction, and proof mechanism |
| [`RESEARCH_NOTE.pdf`](RESEARCH_NOTE.pdf) / [`RESEARCH_NOTE.tex`](RESEARCH_NOTE.tex) | Complete self-contained Research Note (PDF and LaTeX source) |
| [`CITATION.cff`](CITATION.cff), [`LICENSE`](LICENSE) | Citation metadata and Apache-2.0 license |

## Notes

- **AI assistance.** The proof search, computational verification, and exposition were developed with extensive assistance from AI language models. AI systems are not authors; the author takes full responsibility for the released work.

## License

This repository is licensed under the Apache License, Version 2.0 (SPDX: `Apache-2.0`); see [`LICENSE`](LICENSE).

## Citation

Citation metadata is also provided in [`CITATION.cff`](CITATION.cff):

```bibtex
@misc{le_2026_optimal_palette_and_polylog_rainbow_spanning_universality,
  author       = {Linh V. H. Le},
  title        = {Exact-Palette Rainbow and Transversal Spanning Universality in Random Hypergraphs},
  year         = {2026},
  doi          = {10.5281/zenodo.25432479},
  url          = {https://doi.org/10.5281/zenodo.25432479}
}
```
