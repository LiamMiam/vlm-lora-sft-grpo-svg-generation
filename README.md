# Teaching a Vision-Language Model to Draw: LoRA, SFT and GRPO

> Course project from **Multimodal Intelligent System Design (MISD)**, The University of Tokyo, School of Engineering (Fall 2026), done during my exchange from INSA Lyon.
>
> **What is in this repository:** my report and my results. The assignment's starter code, tests and data pipeline were provided by the course and are **not** published here. The missing components were coded with heavy help from AI coding assistants; my own work was mainly running the experiments, designing the ablations, analysing the results and writing the report.

## Summary
I post-trained **Qwen3.5-2B**, a 2.23B-parameter vision-language model, to look at an icon and write the **SVG code** that redraws it, using **LoRA**, supervised fine-tuning (**SFT**) and reinforcement learning with **GRPO** (the method used for DeepSeek-R1).

**Components completed in the course framework:** the LoRA layer (initialisation, forward pass, weight merging), the **reward function** (render the SVG, blurred pixel error, missing-ink penalty, length penalty) and the core of **GRPO** (group-relative advantages, k3 KL estimator, correctly normalised policy-gradient loss). All 31 tests pass.

**Compute:** SFT on 4,000 icons on my 6 GB laptop GPU (memory spilling into system RAM, 4h20); both GRPO runs and all evaluations on an **Azure NVIDIA T4 VM** that I set up and operated myself (SSH, tmux, scp).

LoRA trains **15.6M parameters (0.7%)**: full fine-tuning with Adam would need ~36 GB, more than twice a T4.

## Results (200 test icons)
| Model | Valid SVG | mse_score | DINOv2 similarity | Answers stuck in a loop |
|---|---|---|---|---|
| Pretrained | 50.5% | −0.118 | 0.667 | 49.5% |
| SFT | 82.0% | 0.269 | 0.841 | 18.0% |
| **GRPO (step 60)** | **93.0%** | **0.339** | **0.895** | **7.0%** |

## Experiment: reward hacking
Before training, I analysed the reward: with a plain pixel MSE, an **empty drawing beats 58% of the SFT drawings**. I then trained GRPO with that naive reward, and the policy did exactly what I predicted: it learned to **draw less** (answers half as long, 98% of drawings with less ink than the target). It is the only model that "beats" a blank page on the metric it optimises, while every resemblance metric falls below SFT — a concrete case of Goodhart's law.

## Report
📄 [`Assignment3_Report.pdf`](Assignment3_Report.pdf)

**Skills:** LoRA / PEFT · SFT · reinforcement learning (GRPO) · reward design · reward hacking · vision-language models · Hugging Face · Azure GPU VM

---
Liam Le Touzé — final-year Computer Science engineering student, INSA Lyon · exchange student, The University of Tokyo
