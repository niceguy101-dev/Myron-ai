# Myrion AI — Experiment 1

**Early learning experiment · NLP inference benchmarking · Python/PyTorch**

**Explore:** [Original Jupyter notebook](Myrion_AI_Experiment_1.ipynb) · [Dependencies](requirements.txt) · [Recorded results](#recorded-results-from-the-notebook)

An **early exploratory AI performance experiment**, shared as part of my learning and development in machine learning systems.

This Jupyter notebook uses an existing pretrained **DistilBERT sentiment-classification model** (from Hugging Face Transformers) to investigate CPU inference, batch size, latency, throughput, and process memory use.

## What I tried

1. Load the pretrained sentiment classifier and run a sample prediction.
2. Benchmark CPU inference at batch sizes **1, 2, 4, 8, and 16**, using a small set of eight sample sentences (repeated when needed).
3. Measure median batch execution time over five timed repetitions after one warm-up.
4. Estimate throughput in texts per second and examine process resident memory.
5. Select the fastest-throughput configuration *if* its measured batch latency is at most **0.150 seconds**.

## Recorded results from the notebook

| Batch size | Median batch latency (s) | Throughput (texts/s) | Process RAM (MB) |
| ---: | ---: | ---: | ---: |
| 1 | 0.2323 | 4.30 | 676.7 |
| 2 | 0.3030 | 6.60 | 678.3 |
| 4 | 0.7771 | 5.15 | 678.4 |
| 8 | 1.0730 | 7.46 | 683.0 |
| 16 | 1.3120 | 12.19 | 687.7 |

**Observed outcome:** None of the tested configurations met the 0.150-second **batch** latency constraint. These are saved outputs from the original notebook, **not independently reproduced performance claims**. Actual timings depend on the hardware, software versions and execution environment.

## How to try it

Install Python, Jupyter and the packages in `requirements.txt`, then open `Myrion_AI_Experiment_1.ipynb` and run the cells in order. The notebook includes a `!pip install` command for some of its dependencies; the requirements file lists all main packages explicitly. The first run downloads the model from Hugging Face.

## Scope and limitations

This was an early learning experiment, not a novel model or a validated production optimiser. The pretrained model is **not my original model**. The input sentences are a tiny, partly repeated synthetic workload; CPU inference timings use only five repetitions and should not be generalised across hardware. Process RSS is **not** a precise measure of inference-specific memory. A fixed total-batch latency constraint differs from per-request latency. Results and methodology are preserved in the notebook as an honest record of this stage of experimentation, rather than retroactively polished.
