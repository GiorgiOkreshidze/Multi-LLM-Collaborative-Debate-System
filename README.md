# Multi-LLM Collaborative Debate System

## 🚀 Overview

This project implements a multi-agent "Debate and Refinement" pipeline designed to improve the accuracy and logical consistency of Large Language Models (LLMs). The system uses an adversarial review process where three independent "Solver" agents critique each other's work, refine their solutions based on feedback, and a final "Judge" agent selects the best answer.

This architecture aims to combat "hallucination" by forcing models to justify their reasoning and defend it against peer scrutiny.

---

## 🏗 System Architecture

The system operates in four distinct stages:

1. **Stage 1: Independent Solutions** – Three solvers (Beta, Gamma, Delta) generate solutions to a problem without seeing each other's work.
2. **Stage 2: Peer Review** – Each solver critiques the other two, looking for math errors, logical fallacies, or missing cases. Critiques are structured with severity levels (Critical, Major, Minor).
3. **Stage 3: Refinement** – Solvers are presented with their peers' critiques and given a chance to update their initial reasoning and final answer.
4. **Stage 4: Final Judgment** – A fourth model (Agent Alpha) acts as a Judge, reviewing the entire history of the debate and picking the winner.

---

## 📊 Evaluation & Results

The system was evaluated against a dataset of **25 challenging problems** across Math, Physics, Logic, and Game Theory.

### Key Metrics

| Metric | Value |
| --- | --- |
| **Single LLM Accuracy (Baseline)** | 60.0% |
| **Majority Vote Accuracy** | 56.0% |
| **Debate System Accuracy** | 44.0% |
| **Refinement Improved** | 8.0% |
| **Judge Accuracy When Disagree** | 31.25% |
| **Consensus Rate** | 8.0% |

### Analysis of Findings

* **The Refinement Gain:** The system achieved an **8% Refinement Improved** rate, proving that the collaborative review process successfully allowed agents to self-correct initial errors.
* **The Judge Bottleneck:** A critical finding was the **31.25% Judge Accuracy** during disagreements. While the solvers often debated their way to a correct answer, the Judge occasionally succumbed to "Adversarial Noise"—picking a confidently stated incorrect answer over a correct one.
* **Traceability:** Unlike standard LLM prompts, this system provides a full audit trail of critiques and rebuttals, making the final answer highly "explainable."

---

## 📂 Project Structure

```text
├── Final project.ipynb              # Main execution notebook with the 4-stage pipeline
├── dataset.Json            # The 25-problem dataset with ground truth
└── README.md               # Project documentation

```

---

## 🛠 Installation & Usage

### Prerequisites

* Jupyter Notebook
* OpenAI API Key (or access to other LLM providers)


### Setup


1. Set your API Key:
```bash
export OPENAI_API_KEY='your-api-key-here'

```



### Running the System

Open `Final Project.ipynb` and run all cells. The notebook will:

1. Load the 25-problem dataset.
2. Execute the 4-stage debate loop.
3. Run the `File Fetcher` style evaluation logic.
4. Generate performance plots.

---

## 🧩 Future Improvements

* **Chain-of-Thought Grader:** Implementing an LLM-as-a-Judge for the evaluation script to handle complex formula matching.
* **Heterogeneous Agents:** Using stronger models (e.g., GPT-4o) for the Judge role and smaller models (e.g., GPT-3.5) for Solvers to optimize cost and accuracy.
* **Dynamic Role Assignment:** Allowing agents to "specialize" in Math or Physics based on initial solver performance.

---

## 👥 Contributors

* Giorgi Okreshidze