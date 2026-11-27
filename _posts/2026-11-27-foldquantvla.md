---
title: "FoldQuantVLA: running robot policies with native INT4"
subtitle: "How we carry one activation transform from calibration to TensorRT, and what two INT8 projection types changed on a real robot."
date: 2026-11-27
permalink: /blog/foldquantvla/
lang: en
translation_url: /vi/blog/foldquantvla/
tags: [VLA, Quantization, TensorRT, Jetson]
learning_order: 12
paper_year: 2026
learning_stage: Edge deployment
foldquant_media: true
visual_image: /assets/figures/foldquantvla-method.svg
visual_image_mobile: /assets/figures/foldquantvla-method-mobile.svg
visual_alt: "FoldQuantVLA fits a shared activation transform offline, folds its inverse into each consuming weight, and applies the transform in a fused runtime prologue before integer matrix multiplication."
visual_caption: "The FoldQuantVLA pipeline. The language backbone and action expert use integer GEMMs at selected projections. The vision encoder and action decoder stay in floating point. Source: FoldQuantVLA project."
---

On Jetson AGX Orin, our GR00T N1.7 TensorRT engine took **146 ms** from observation to action. Quantizing the targeted projections to W4A4 brought that down to **119 ms**. Keeping the language attention-output and feed-forward down projections at W8A8 brought latency to **120 ms**, and observed task success on our robots rose from **64/80 to 74/80** compared with uniform W4A4. The extra millisecond bought back ten successful trials in this evaluation. [FoldQuantVLA preprint, Sections VI and VIII](https://arxiv.org/html/2609.24433)

{% include foldquant-video.html clip="overview" %}

## Where four bits go

A vision-language-action (VLA) policy turns images and instructions into robot commands. In the models we evaluated, a language backbone processes the context and an action expert repeatedly refines an action chunk. Both blocks contribute to observation-to-action latency. An error in the generated action can also change what the camera sees on the next policy call.

In W4A4, both weights and activations enter the targeted matrix multiplication as four-bit integers. FoldQuantVLA applies this to projections in the language backbone and action expert. Their outputs return to floating point, and operations such as attention, residual additions, and nonlinearities continue in their original representation. This scope matters when reading the latency numbers, which include the work outside the quantized projections. [Method and scope](https://arxiv.org/html/2609.24433#S3)

## One transform per activation site

For a projection with input `x` and weights `W`, choose an invertible transform `T` and rewrite the multiplication before rounding:

```text
z = T x
W_fold = W T^-1
W_fold z = W x
```

Channel scaling moves some of the activation range into the weights. A block Hadamard rotation mixes the scaled channels. The identity above lets us choose these coordinates for quantization while preserving the original projection in exact arithmetic. Once we round the weights and activations, the outputs can differ.

The folding decision belongs at the **activation site**. If Q, K, and V read the same activation, each projection must absorb the inverse of the transform applied to that input. If the runtime applies a different transform from the one folded into the weights, the two transforms fail to cancel even before rounding. GPTQ also needs calibration samples in the same coordinates that the kernel will see. [Consistent folding, Section III](https://arxiv.org/html/2609.24433#S3)

{% include foldquant-fold.html %}

## What runs offline and on the GPU

During calibration, we collect activation samples from policy inputs and fix the per-site transforms. We apply each transform to the calibration samples used by GPTQ, fold the inverse into the corresponding weights, then round and pack the W4A4 weights. This is post-training quantization, so the policy does not need retraining.

At inference time, the TensorRT prologue applies the remaining activation transform and computes a fresh scale for each token. The custom plugin multiplies the integer operands, accumulates in INT32, and rescales the output using the token scale and the weight scale for each output channel. The fixed weights are folded offline. The transform on each new activation is still part of the runtime cost. [Algorithm and TensorRT code](https://github.com/cair-vinuni/FoldQuantVLA)

## What the latency baseline tells us

Across three GR00T checkpoints and π₀.₅ at batch 1, native W4A4 gave **1.20–1.33×** speedup on Jetson AGX Orin and **1.25–1.52×** on the RTX 4070 Ti SUPER, each against its own floating-point TensorRT engine. On Orin, building the floating-point engine already captured most of the improvement from eager PyTorch. The float TensorRT comparison shows the incremental gain from the low-bit deployment. [Figure 4 and Section VI](https://arxiv.org/html/2609.24433#S6)

## Why keep two projection types at INT8?

`o_proj` and `down_proj` write the attention and MLP outputs back to the language residual stream. They were useful places to spend more bits in our checkpoints. Using W8A8 at those sites improved the worst held-out decoded-action cosine on all four models. For GR00T N1.6 it rose from **0.461 to 0.850**. The N1.6 and N1.7 deployment comparisons also changed the calibration preset, so their gains are for the full configuration. Preset-matched comparisons did not establish a gain on LIBERO. [Section VII](https://arxiv.org/html/2609.24433#S7)

| GR00T N1.7 configuration | Orin latency | Physical trials passed |
| :--- | ---: | ---: |
| BF16 TensorRT | 146 ms | 72/80 (90.0%) |
| W8A8 | 127 ms | 70/80 (87.5%) |
| W4A4 | 119 ms | 64/80 (80.0%) |
| W4A4 with `o_proj` and `down_proj` at W8A8 | 120 ms | 74/80 (92.5%) |

The physical evaluation covered three SO-101 tasks and one single-arm ALOHA task, with 20 trials per task and configuration. The cost of selective INT8 depends on the checkpoint. On π₀.₅ it added **31 ms** on Orin, compared with **1 ms** for N1.7. [Figure 4 and Tables V–VI](https://arxiv.org/html/2609.24433)

{% include foldquant-results.html %}

## Real-robot rollouts

These SO-101 clips show Scene 5 of the blue-on-red block task with two GR00T N1.7 configurations on Jetson AGX Orin. Each clip shows one selected episode at 4× playback speed. The table above reports success across all four tasks.

<div class="fq-video-pair">
  {% include foldquant-video.html clip="uniform" %}
  {% include foldquant-video.html clip="selective" %}
</div>

The ALOHA clip shows the single-arm task of putting a banana in a pot and closing the lid, using the selective INT8 configuration.

{% include foldquant-video.html clip="aloha" %}

[Full rollout gallery and configurations](https://review-artifact-27f4.github.io/foldquantvla/#robot-demos)

## What I would measure first

The recipe is checkpoint-dependent. In the paper's exploratory SmolVLA configuration, W4A4 reached 27.1% on LIBERO versus 71.1% for BF16. [Limitations, Section IX](https://arxiv.org/html/2609.24433#S9)

I would start with a compiled floating-point engine on the target device, then measure the full policy call at the batch size used on the robot. I would compare decoded actions under the same initial noise, looking at coordinate errors and the worst observations alongside average cosine. The last check is a closed-loop rollout. It tells you whether a difference in the action chunk actually changes the task outcome.

[Paper](https://arxiv.org/abs/2609.24433) · [Code and reproducibility instructions](https://github.com/cair-vinuni/FoldQuantVLA)
