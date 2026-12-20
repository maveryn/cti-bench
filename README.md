<h1 align="center">CTIBench</h1>

<p align="center">
  <strong>A Benchmark for Evaluating LLMs in Cyber Threat Intelligence</strong><br>
  NeurIPS 2024 · Datasets and Benchmarks Spotlight
</p>

<p align="center">
  <a href="https://maveryn.github.io/cti-bench/"><img alt="Project Page" src="docs/assets/badges/project.svg"></a>
  <a href="docs/assets/pdfs/ctibench.pdf"><img alt="Paper" src="docs/assets/badges/paper.svg"></a>
  <a href="https://arxiv.org/abs/2406.07599"><img alt="arXiv" src="docs/assets/badges/arxiv.svg"></a>
  <a href="https://huggingface.co/datasets/AI4Sec/cti-bench"><img alt="Dataset" src="docs/assets/badges/dataset.svg"></a>
  <a href="evaluation/evaluation.ipynb"><img alt="Evaluation" src="docs/assets/badges/evaluation.svg"></a>
</p>

CTIBench is a benchmark for evaluating how well language models apply cyber
threat intelligence (CTI) knowledge to vulnerability descriptions and threat
reports. It contains **4,610 examples across five tasks**. Among the five
models evaluated, ChatGPT-4 achieved the highest accuracy on knowledge
questions (71.0%) and root-cause mapping (72.0%). Gemini-1.5 had the lowest
mean absolute deviation in severity scores (1.09 points).

<p align="center">
  <img src="docs/assets/figures/ctibench-overview.png" alt="CTIBench tasks and their sources" width="92%">
</p>

## Tasks

[Explore an example from each task](https://maveryn.github.io/cti-bench/#tasks) or download the TSV files below.

| Task | Examples | Input | Target |
| --- | ---: | --- | --- |
| [CTI-MCQ](data/cti-mcq.tsv) | 2,500 | CTI knowledge question | One of four options |
| [CTI-RCM](data/cti-rcm.tsv) | 1,000 | Vulnerability description | CWE identifier |
| [CTI-VSP](data/cti-vsp.tsv) | 1,000 | Vulnerability description | CVSS v3.1 vector |
| [CTI-ATE](data/cti-ate.tsv) | 60 | Threat description | MITRE ATT&CK technique IDs |
| [CTI-TAA](data/cti-taa.tsv) | 50 | Anonymized threat report | Threat actor |

The [2021 comparison split](data/cti-rcm-2021.tsv) adds 1,000 root-cause
mapping examples outside the main benchmark. CTI-TAA reference labels are in
the [formatted responses](evaluation/responses/cti-taa-responses.tsv).

## Results

[Table 1 of the paper](docs/assets/pdfs/ctibench.pdf#page=7) reports accuracy
(%) for MCQ, RCM and TAA, mean absolute deviation (MAD) for VSP, and F1 for ATE.

| Model | MCQ ↑ | RCM ↑ | VSP ↓ | ATE ↑ | TAA correct ↑ | TAA plausible ↑ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| ChatGPT-4 | **71.0** | **72.0** | 1.31 | **0.6388** | **52** | **86** |
| ChatGPT-3.5 | 54.1 | 67.2 | 1.57 | 0.3108 | 44 | 62 |
| Gemini-1.5 | 65.4 | 66.6 | **1.09** | 0.4612 | 38 | 74 |
| LLAMA3-70B | 65.7 | 65.9 | 1.83 | 0.4720 | **52** | 80 |
| LLAMA3-8B | 61.3 | 44.7 | 1.91 | 0.1562 | 28 | 36 |

For attribution, *correct* includes recognized aliases. *Plausible* also
counts related groups. [Explore the error analysis](https://maveryn.github.io/cti-bench/#analysis).

## Evaluation

Open the [evaluation notebook](evaluation/evaluation.ipynb) from `evaluation/`
and set `model_name` to a column in the [released responses](evaluation/responses/).
The notebook scores MCQ, RCM, VSP and TAA. The ATE column above reports the
published results. The [prediction notebook](evaluation/model-prediction.ipynb)
and [raw logs](logs/) document how responses were collected.

[License](LICENSE.txt)

## Star History

[![CTIBench Star History](https://api.star-history.com/svg?repos=maveryn/cti-bench&type=date&legend=top-left)](https://www.star-history.com/#maveryn/cti-bench&type=date&legend=top-left)

## Citation

If you use CTIBench in your research, please cite the paper.

```bibtex
@article{alam2024ctibench,
  title = {CTIBench: A Benchmark for Evaluating LLMs in Cyber Threat Intelligence},
  author = {Alam, Md Tanvirul and Bhusal, Dipkamal and Nguyen, Le and Rastogi, Nidhi},
  journal = {Advances in Neural Information Processing Systems},
  volume = {37},
  pages = {50805--50825},
  year = {2024}
}
```

[Download BibTeX](CITATION.bib)
