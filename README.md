# Arabic-Software-Maintenance-Classification
Dataset and Python code for Arabic app review classification for software maintenance tasks in zero shot learning

## Overview

This repository contains the dataset, and Python implementation for evaluating Large Language Models (LLMs) on zero-shot classification of Arabic mobile application reviews for software maintenance tasks.

The study investigates the ability of Arabic and multilingual LLMs to identify software maintenance-related issues, assign appropriate categories, and generate explanations.

## Research Objectives

1. Evaluate LLMs for zero-shot classification of Arabic app reviews.
2. Classify reviews into software maintenance categories.
3. Compare the classification performance of different LLMs.
4. Evaluate generated explanations.

## Classification Categories

| Label | Category |
| 0 | Bug |
| 1 | Feature Request |
| 2 | Environment Adaptation |
| 3 | Not Related |

## Evaluated Models

The experiments include the following models:

- ALLAM-2-7B
- Qwen3.8-27B
- Llama 3.3 70B Instruct Turbo
- GPT-6 Luna

## Repository Structure

- `ExpertLabeled`: Evaluation reviews and expert labels.
- `zero_shot_classification_github`: Python scripts for LLM classification and explanation evaluation.


## Running the Experiments

The main experimental notebook is:

`zero_shot_classification_github.ipynb`


## Reproducibility

The repository provides the experimental code, prompts, evaluation procedures, and permitted research data to support reproducibility.

## Data Availability

Dataset redistribution is subject to the licenses and terms of the original data sources.

## Citation

Please cite the associated research paper when using this repository. Citation details will be added following publication.

## License

The licensing terms for the code and datasets will be specified separately where applicable.
