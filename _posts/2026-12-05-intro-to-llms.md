---
layout: post
title: "Intro to Large Language Models"
date: 2026-12-05
description: "Notes from Andrej Karpathy's [1hr Talk] Intro to Large Language Models."
---

Andrej Karpathy's [\[1hr Talk\] Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) is a great intro to LLMs, here are my high-level notes.

## What is a model?

- A parameters file + an execution file.

## Pretraining (Stage 1)

- Trained on terabytes of data for next word/token prediction.
- You can think of the trained weights as a lossy compression of the training corpus.
- The output is the base model, which acts as a document generator.
    - Can hallucinate plausible-sounding facts because compression is lossy.

## Posttraining (Stages 2 & 3)

- Converts from base document generator into a chat assistant.
- Stage 2 — Supervised Fine-Tuning (SFT): Swap out the training corpus, continue training on human-written Q&A assistant conversations.
- Stage 3 — Comparisons / RLHF: It is much easier for humans to compare candidate answers than to write great answers from scratch (e.g., grading haikus or complex code). Humans rank multiple model outputs, and RL trains the model to prefer higher-ranked responses.
- Labeling increasingly uses LLMs to draft, verify, and curate synthetic training data alongside human reviewers.

## Scaling Laws

- Model performance (next-token prediction accuracy) scales with the number of parameters and amount of training data.
- Next-token prediction accuracy has a high correlation on performance on evals we actually care about.

## Security

- Jailbreaks: Bypass safety/refusal training via roleplay framing, encoding tricks (e.g., Base64), adversarial suffixes, or hidden pixel noise in images.
- Prompt injection: Hide malicious instructions inside untrusted external data (webpages, images, shared docs) to hijack tool-using assistants or exfiltrate private data.
- Data poisoning: Supply-chain attack planting rare trigger phrases in training data so the model behaves normally on benchmarks but executes a hidden backdoor when triggered.
