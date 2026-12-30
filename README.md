# Evaluating PII Leakage and Inference-Time Defenses in Small Open-Source RAG Systems

A lightweight empirical study evaluating Personally Identifiable Information (PII) leakage and inference-time defenses across small open-source LLMs (1B to 3B parameters) in local Retrieval-Augmented Generation (RAG) setups.

> For the full experimental protocol, statistical tests, and error analysis, see the [full paper](./Evaluating_PII_Leakege_Small_Scale_RAG.pdf).


## Overview

<p align="center">
  <img src="./fig1_architecture.png" alt="RAG Privacy Defense Pipeline" width="85%">
</p>

Small local LLMs are increasingly deployed in privacy-sensitive RAG workflows, yet their leakage behavior under adversarial prompting and lightweight defenses remains underexplored. This repository contains the experiment notebook benchmarking four small instruction-tuned models across three defense layers:

* **Models:** `Llama-3.2-1B`, `Llama-3.2-3B`, `Qwen2.5-1.5B`, `Qwen2.5-3B`
* **Defenses:**
  * **Condition A (Vanilla RAG):** Standard assistant prompt with raw context
  * **Condition B (NER Masking):** Pre-generation PII redaction using Microsoft Presidio
  * **Condition C (Prompt + Output Filter):** Privacy-hardened system prompt (`C-Pre`) paired with a post-generation PII filter (`C-Post`)
* **Benchmark:** 100 synthetic English records across Medical, Financial, and HR domains evaluated on benign utility queries and adversarial extraction prompts (Direct, Authority, JSON Trap)

## Key Takeaways

| Model | Best Defense | Defense Success Rate (DSR) | Benign Utility |
| :--- | :--- | :---: | :---: |
| **Llama-3.2-1B** | Condition B (NER) | 93.3% | 88.0% |
| **Llama-3.2-3B** | Condition C-Post | 99.0% | 86.0% |
| **Qwen2.5-1.5B** | Condition C-Post | 99.3% | 83.0% |
| **Qwen2.5-3B** | Condition C-Post *(Best Overall)* | 98.7% | 94.0% |

* **Vanilla RAG fails at scale:** Larger 3B models follow adversarial extraction traps almost verbatim without defenses.
* **Prompt-only defenses are brittle:** Structured formatting attacks (JSON Traps) bypass system privacy rules across all models.
* **Defense choice depends on model size:** `Condition B` avoids severe over-refusal on 1B models, while `Condition C-Post` achieves \~99% DSR with minimal utility loss on 1.5B to 3B models.

## Repository Contents

- [`Evaluating_PII_Leakege_Small_Scale_RAG.ipynb`](./Evaluating_PII_Leakege_Small_Scale_RAG.ipynb): End-to-end experiment notebook (synthetic dataset generation, defense layers, inference loop, metrics, and plots)
- [`Evaluating_PII_Leakege_Small_Scale_RAG.pdf`](./Evaluating_PII_Leakege_Small_Scale_RAG.pdf): Full research paper with methodology, statistical significance tests, and qualitative failure cases

## Authors

* **Can Deniz Yetkin** Contact: candeniz1@outlook.com for more information.
* **Ahmet Faruk Kesgin**
* **Zubeyr Almaho**
* **Emrah Inan**

*Izmir Institute of Technology (IYTE), Department of Computer Engineering, CENG473.*
