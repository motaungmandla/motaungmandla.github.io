---
layout: project
type: project
image: img/chatbot-scratch.png
title: "Contextual Chatbot (From Scratch)"
date: 2026-08-10
published: true
labels:
  - PyTorch
  - NLP
  - Transformers
  - Python
summary: "Building a small, context-aware conversational agent from the ground up to understand the fundamentals of LLM architecture."
---

## Overview
While it's easy to wrap an API like OpenAI's, truly understanding NLP requires building from the ground up. This project is a small-scale, context-aware chatbot trained from scratch (not fine-tuned from a massive pre-trained base).

## Key Features
- **Context Window:** Implements a sliding window attention mechanism to remember previous turns in a conversation.
- **Architecture:** Built using PyTorch, utilizing a lightweight Transformer decoder block.
- **Training Data:** Trained on a curated dataset of conversational pairs and technical Q&A.

## Inference Demo
See the chatbot handling multi-turn context and technical questions in the video below:
> *(https://youtu.be/CckLg-uObA0?si=ABRArm1Btgn5Bni2)*

## Learning Outcome
This project demystifies the "magic" of Large Language Models. By building the attention layers, token embeddings, and training loop myself, I gained a deep understanding of how models like Whisper and NLLB actually work under the hood.
