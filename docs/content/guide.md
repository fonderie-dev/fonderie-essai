---
title: "Guide"
description: "How to use Essai: installation, task files, evaluation runs, overlap checks and comparison with uncertainty. Outline; coming soon."
summary: "Evaluation of a pinned model on a defined task, including the run record and the uncertainty of the result."
lede: "The guide describes how to evaluate a pinned model on a specified task, document the run for replication and report the uncertainty of the result."
outlineTitle: "Planned chapters"
outline:
  - id: installation
    title: "Installation"
    text: "Install a released version and add the optional model libraries only if they are required."
  - id: first-evaluation
    title: "A first evaluation"
    text: "Evaluate a tiny local model deterministically on a synthetic task using the CPU."
  - id: tasks
    title: "Writing a task"
    text: "Specify the inputs, references, metric and exact prompt or scoring procedure in a versioned task file."
  - id: runs
    title: "Running an evaluation"
    text: "Pin the model to a commit hash and keep the seeds and decoding settings fixed during evaluation."
  - id: outputs
    title: "Run record and per-item outputs"
    text: "Examine the information recorded for each run in accordance with the [Fonderie run record](https://fonderie-dev.github.io/website/methode/#the-run-record) and interpret the outputs for individual items."
  - id: overlap
    title: "Train–test overlap"
    text: "Before reporting a result, check the evaluation items for overlap with the training manifest from [Affinage](https://fonderie-dev.github.io/fonderie-affinage/)."
  - id: comparison
    title: "Comparing models"
    text: "Use the same tasks to compare models, model revisions and changes made with [Burin](https://fonderie-dev.github.io/fonderie-burin/)."
  - id: uncertainty
    title: "Reporting with uncertainty"
    text: "Report and interpret bootstrap intervals in place of isolated point estimates."
---

## Available now: install from source

A release is not yet available. To install and test the current scaffold,
clone the repository and run the following commands.

```sh
git clone https://github.com/fonderie-dev/fonderie-essai.git
cd fonderie-essai
python -m pip install -e ".[dev]"
python -m pytest
```

The tests require neither a GPU nor downloads.
