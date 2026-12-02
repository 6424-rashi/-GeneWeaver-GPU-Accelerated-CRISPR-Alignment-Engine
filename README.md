# -GeneWeaver-GPU-Accelerated-CRISPR-Alignment-Engine
# GeneWeaver – GPU-Accelerated CRISPR Alignment Engine

## Project Overview
GeneWeaver is a Python-based bioinformatics project designed to identify potential CRISPR off-target DNA sequence matches using sequence alignment techniques.

The project aims to explore high-performance computing through CPU-based alignment, GPU acceleration, and distributed computing.

## Current Development Status

**Stage 1 – CPU-Based DNA Alignment (Completed)**

Implemented features:
- FASTA file parsing using BioPython.
- DNA sequence validation.
- Sliding-window sequence alignment.
- Mismatch detection.
- Identification of exact and approximate DNA matches.
- Execution-time measurement.
- Initial chunk-based alignment implementation.

## Technologies Used
- Python
- BioPython
- VS Code
- Git and GitHub

## Project Structure
```text
GeneWeaver/
├── data/
│   └── sample.fasta
├── src/
│   └── main.py
├── results/
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd GeneWeaver
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Run the Project

```bash
python src/main.py
```

Enter a DNA target sequence containing A, T, C and G when prompted.

## Current Testing

Test dataset: Artificial FASTA sample.

Target DNA: `ATCGGCTA`

Maximum allowed mismatches: 2

Initial test results:
- Total potential matches: 6
- Exact matches: 3
- One-mismatch matches: 3

## Future Development

- Stage 2: Numba CUDA GPU acceleration.
- Stage 3: Dask distributed computing.
- Stage 4: Biological scoring and PAM recognition.
- Stage 5: Performance optimization and Textual terminal dashboard.

## Disclaimer
This is an educational and experimental bioinformatics project. Its current sequence-matching results are not validated predictions of CRISPR editing outcomes.

**Project Status:** Stage 1 – CPU Alignment Completed.
# GeneWeaver – Stage 2: CUDA GPU Acceleration

## Overview

Stage 2 of GeneWeaver focuses on accelerating DNA sequence alignment using NVIDIA CUDA and Numba.

In Stage 1, a CPU-based alignment engine was developed to identify exact and approximate DNA sequence matches using a sliding-window approach.

In Stage 2, the CPU implementation will be extended with GPU-based parallel processing to improve alignment performance on large DNA sequences.

## Objectives

- Understand GPU parallel computing and CUDA architecture.
- Convert DNA sequences into numerical arrays.
- Implement custom CUDA kernels using Numba.
- Perform parallel DNA mismatch calculations.
- Manage CPU and GPU memory transfers.
- Benchmark CPU and GPU execution times.
- Validate GPU results against the CPU baseline.

## Technologies Used

- Python
- NumPy
- Numba
- Numba CUDA
- NVIDIA CUDA
- Google Colab

## Development Environment

The development environment uses Google Colab to access an NVIDIA GPU because the local development machine does not have an NVIDIA GPU.

GPU availability depends on the cloud environment and resource allocation.

## Project Workflow

1. Load DNA sequences from FASTA files.
2. Convert nucleotide characters into numerical values.
3. Transfer encoded DNA arrays from CPU memory to GPU memory.
4. Launch CUDA kernels to compare DNA sequence windows in parallel.
5. Calculate mismatch counts for candidate sequences.
6. Transfer alignment results back to CPU memory.
7. Compare GPU results with the CPU implementation.
8. Measure and analyze execution time.

## DNA Encoding

DNA nucleotides are represented using numerical values:

| Nucleotide | Numerical Value |
|---|---:|
| A | 0 |
| T | 1 |
| C | 2 |
| G | 3 |

This representation allows DNA sequences to be processed efficiently using NumPy arrays and CUDA kernels.

## CUDA Implementation

The GPU alignment engine uses the `@cuda.jit` decorator provided by Numba CUDA.

Each CUDA thread is responsible for processing a candidate DNA sequence window.

The kernel calculates the number of mismatches between the target sequence and the candidate sequence.

The GPU processes multiple candidate windows simultaneously.

## Memory Management

The implementation uses:

- Host memory: CPU RAM.
- Device memory: NVIDIA GPU VRAM.
- Host-to-device transfer: DNA arrays copied to GPU.
- Device-to-host transfer: Alignment results copied back to CPU.

Memory management is important when processing large genomic datasets.

## Performance Benchmarking

The GPU implementation will be compared with the CPU baseline using the same target sequence and dataset.

Benchmarking will consider:

- CPU execution time.
- GPU kernel execution time.
- GPU memory transfer time.
- Total GPU execution time.
- Number of DNA windows processed.
- Alignment result correctness.

The performance improvement will be calculated as:

**Speedup = CPU execution time / GPU execution time**

The 100x speedup mentioned in the project plan is a target for experimentation, not a guaranteed result.

## Testing

The GPU implementation will be validated using the sample FASTA dataset from Stage 1.

Testing will verify:

- Correct DNA encoding.
- Correct mismatch counts.
- Correct candidate positions.
- Agreement between CPU and GPU results.
- Handling of DNA sequences with different lengths.
- GPU memory allocation and result retrieval.

## Current Development Status

Stage 2 is currently under development.

Planned milestones:

- GPU environment setup.
- DNA numerical encoding.
- First CUDA kernel.
- Parallel mismatch calculation.
- GPU memory transfers.
- CPU versus GPU performance benchmarking.

## Future Development

After Stage 2, GeneWeaver will continue with:

- Stage 3: Dask distributed processing.
- Stage 4: PAM recognition and off-target candidate scoring.
- Stage 5: Textual terminal dashboard.
- Final integration, testing and optimization.

## Disclaimer

GeneWeaver is an educational bioinformatics and high-performance computing project. Its current alignment results are experimental and are not intended for clinical use or as validated predictions of CRISPR editing outcomes.

**Project:** GeneWeaver  
**Stage:** 2 – CUDA GPU Acceleration  
**Status:** In Progress
