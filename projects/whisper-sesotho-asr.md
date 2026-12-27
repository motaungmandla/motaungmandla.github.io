---
layout: project
type: project
image: img/whisper-sesotho.png
title: "Sesotho Audio Transcription (Whisper-Tiny)"
date: 2026-07-20
published: true
labels:
  - ASR
  - Whisper
  - Custom Tokenizer
  - PyTorch
summary: "Building a speech-to-text pipeline for Sesotho. After Wav2Vec failed, I built a custom tokenizer and successfully fine-tuned Whisper-tiny."
---

## The Journey (Iterative Engineering)
Building Automatic Speech Recognition (ASR) for Sesotho wasn't a straight line. This project documents the iterative process of finding the right architecture for a low-resource language.

### Phase 1: The Wav2Vec Failure
I initially attempted to fine-tune **Wav2Vec 2.0**. It failed to converge meaningfully because the default tokenizer couldn't handle Sesotho's agglutinative morphology (words formed by stringing together morphemes). The model was choking on out-of-vocabulary tokens.

### Phase 2: Building a Custom Tokenizer
Instead of forcing a square peg into a round hole, I trained a **custom SentencePiece tokenizer** from scratch on a large corpus of Sesotho text. This tokenizer understands the language's specific prefix/suffix structures.

### Phase 3: Whisper-Tiny Success
Armed with the custom tokenizer, I fine-tuned OpenAI's **Whisper-tiny** model. The results were a massive improvement. The model now successfully transcribes Sesotho audio, handling non-speech elements and varying accents.

## Models & Inference
- **Models:** Uploaded to Google Drive for community use. [Link to GDrive Folder]
- **Inference Demo:** Watch the model transcribe live audio below:
> *(https://youtu.be/RbgsU2eKRww?si=8hVMbdPXyV5ch1SL)*
