<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <img src="docs/assets/banner-light.svg" width="100%" alt="VoxMarkov: Text to speech from scratch, with no neural networks.">
</picture>

<br><br>

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
<img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white" alt="SciPy">
<img src="https://img.shields.io/badge/Hidden_Markov_models-e0457b?style=flat-square" alt="Hidden Markov models">

</div>

## Watch it in under a minute

https://github.com/user-attachments/assets/c25a3697-9279-4717-ba48-b65de0646f4c

## What it does

VoxMarkov turns written text into spoken audio using classical statistics instead of deep learning. Every step can be inspected and explained, which makes it a good way to see how speech synthesis really works.

<table>
  <tr>
    <td width="33%" valign="top"><h3>Breaks text into sounds</h3>Words become 39 speech sounds plus silence.</td>
    <td width="33%" valign="top"><h3>Learns each sound</h3>A small Markov model captures its start, middle and end.</td>
    <td width="33%" valign="top"><h3>Joins them smoothly</h3>A solver finds one natural curve through the whole sentence.</td>
  </tr>
</table>

## From robotic to smoother

Version 1 jumped from one sound to the next in steps. Version 2 also learns how fast speech *changes*, then solves for a smooth path. On 655 sentences neither version had seen:

| Measure (lower is better) | Version 1 | Version 2 |
|---|---|---|
| Words misheard by a speech recogniser | 78.8% | **47.1%** |
| Jumps between sounds | 0.614 | **0.197** (68% less) |
| Spectral distortion | 40.95 dB | **39.31 dB** |

It still sounds synthetic, and about half the words are misheard. The point is how much the maths alone improves it.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/flow-dark.svg">
  <img src="docs/assets/flow-light.svg" width="100%" alt="Text to sounds to Markov model to smoothing and audio">
</picture>

## Run it locally

```bash
git clone https://github.com/Sumukh-2006/VoxMarkov.git
cd VoxMarkov
conda create -n tts-hmm python=3.11 -y && conda activate tts-hmm
pip install -r requirements.txt
```

Training uses the public [LJ Speech dataset](https://keithito.com/LJ-Speech-Dataset/). The [technical guide](docs/GUIDE.md) covers download, training and evaluation step by step.

## Dig deeper

[Two-page summary](documentation/ML_Mini_Project_Writeup.pdf) · [Overview](documentation/01_PROJECT_OVERVIEW.md) · [Version 1](documentation/02_V1_COMPLETE_PIPELINE.md) · [Version 2](documentation/03_V2_COMPLETE_PIPELINE.md)

## Who built it

[**Sumukh Shandilya**](https://github.com/Sumukh-2006) and **Manoj Shrikant Gaonkar**.
