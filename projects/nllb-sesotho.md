---
layout: project
type: project
image: img/nllb-sesotho.png
title: "NLLB-200 Fine-Tuning for Sesotho Translation"
date: 2026-06-15
published: true
labels:
  - PyTorch
  - HuggingFace
  - NLP
  - Low-Resource Languages
summary: "Fine-tuning Meta's NLLB-200 model to bridge the English-Sesotho translation gap for low-resource contexts."
---

## Overview
Machine translation models often fail on low-resource languages like Sesotho due to a lack of training data and morphological complexity. This project focuses on fine-tuning Meta's **NLLB-200 (No Language Left Behind)** model specifically for English ↔ Sesotho translation.

## The Approach
- **Data Curation:** Leveraged the SeSoDa dataset and parallel corpora to create high-quality training pairs.
- **Fine-Tuning:** Applied LoRA (Low-Rank Adaptation) to efficiently fine-tune the massive NLLB-200 model on limited compute resources.
- **Evaluation:** Tested on idiomatic expressions and context-rich sentences, not just direct word-for-word translation.

## Inference Demo
Below is a video demonstration of the model performing live inference on complex Sesotho sentences:
( [Watch Inference Demo](https://youtu.be/OAIM7nU8uXE?si=Ndq_nSJ0Qdbym6UY))

## Why It Matters
This is a foundational step toward building real-time, accessible translation tools for Basotho speakers, allowing them to interact with global technology in their native language.
