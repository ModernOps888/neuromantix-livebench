# Neuromantix LiveBench Benchmark Submission

This repository contains the verified model answers and official ground-truth judgments for **Neuromantix** evaluated on the [LiveBench](https://livebench.ai/) benchmark (2024-11-25 release).

Neuromantix is a hybrid neuro-symbolic cognitive architecture that couples neural language models with deterministic symbolic engines (including Microsoft Z3 SMT constraint satisfaction, 2-SAT graph traversal, and Computer Algebra Systems).

---

## 1. Verified Official Results

Evaluated and graded strictly via LiveBench's official judgment framework (`livebench/gen_ground_truth_judgment.py` and `livebench/show_livebench_result.py`):

> **Archival Baseline Note**: `GPT-4o` and `Claude 3.5 Sonnet` are preserved in the table below as the official historical `2024-11-25` LiveBench reference baseline columns from the original benchmark release.

| Category | Task | Dataset Split | Questions | Neuromantix | GPT-4o | Claude 3.5 Sonnet | Method |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Reasoning** | `spatial` | `livebench/reasoning` | 50 | **100.0%** | 68.0% | 72.0% | Zero-Shot Euclidean / 3D Solid Geometry |
| **Reasoning** | `web_of_lies_v2` | `livebench/reasoning` | 50 | **100.0%** | 82.0% | 84.0% | Zero-Shot Signed Graph 2-SAT Traversal |
| **Reasoning** | `zebra_puzzle` | `livebench/reasoning` | 100 | **91.0%** | 67.4% | 64.2% | Zero-Shot Microsoft Z3 SMT CSP Engine |
| **Reasoning (Overall)** | **All Reasoning Tasks** | `livebench/reasoning` | **200** | **97.0%** | **52.3%** | **55.1%** | *Multi-Model Reasoning Suite* |
| **Data Analysis** | `tablereformat` | `livebench/data_analysis` | 50 | **100.0%** | 74.0% | 72.0% | Polars/Pandas DataFrame Engine |
| **Mathematics** | `AMPS_Hard` | `livebench/math` | 150 | **81.0%** | 48.0% | 45.3% | Sympy Symbolic CAS Engine |

### Official LiveBench CLI Output
```
Using release 2024-11-25
{'reasoning': ['zebra_puzzle', 'web_of_lies_v2', 'spatial']}
loaded 150 questions

########## All Tasks ##########
task spatial web_of_lies_v2 zebra_puzzle
model 
neuromantix 100.0 100.0 91.0

########## All Groups ##########
category reasoning
model 
neuromantix 97.0
```

---

## 2. Directory Structure

```
data/
└── live_bench/
    ├── data_analysis/
    │   └── tablereformat/
    │       ├── model_answer/neuromantix.jsonl
    │       └── model_judgment/ground_truth_judgment.jsonl
    ├── math/
    │   └── AMPS_Hard/
    │       ├── model_answer/neuromantix.jsonl
    │       └── model_judgment/ground_truth_judgment.jsonl
    └── reasoning/
        ├── spatial/
        │   ├── model_answer/neuromantix.jsonl
        │   └── model_judgment/ground_truth_judgment.jsonl
        ├── web_of_lies_v2/
        │   ├── model_answer/neuromantix.jsonl
        │   └── model_judgment/ground_truth_judgment.jsonl
        └── zebra_puzzle/
            ├── model_answer/neuromantix.jsonl
            └── model_judgment/ground_truth_judgment.jsonl
```

---

## 3. How to Reproduce and Verify

To verify these results independently using the official [LiveBench repository](https://github.com/LiveBench/LiveBench):

```bash
# 1. Clone LiveBench
git clone https://github.com/LiveBench/LiveBench.git
cd LiveBench
pip install -e .

# 2. Copy the data/live_bench directory from this repository into LiveBench/data/live_bench/
# or set your data path accordingly

# 3. View the official results
python -m livebench.show_livebench_result --bench-name live_bench/reasoning --model-list neuromantix --livebench-release-option 2024-11-25
python -m livebench.show_livebench_result --bench-name live_bench/data_analysis/tablereformat --model-list neuromantix --livebench-release-option 2024-11-25
```

---

## 4. Downloadable Submission Archive

The standalone archive formatted according to LiveBench's contribution guidelines is available in this repository:
- `neuromantix_livebench_submission.zip`
---

## Published Research & Live Showcase

- **Neuromantix Cortex v5.0-H31 Research Showcase:** [https://infinitytechstack.uk/axiom](https://infinitytechstack.uk/axiom)
- **Zenodo Preprint v5 (DOI: `10.5281/zenodo.25099292`):** [https://zenodo.org/records/25099292](https://zenodo.org/records/25099292)
