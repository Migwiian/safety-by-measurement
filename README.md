# Safety by Measurement

**Discovering, Measuring and Mitigating Cross-Lingual Safety Failures in Large Language Models**

## Overview

As large language models become part of education, public services, research and everyday communication, their safety must be understood in the languages and contexts of the people who use them. For the Global South, this creates a need to take an active role in AI safety research, rather than relying solely on evaluations and conclusions developed elsewhere.

This project contributes to that effort by examining whether safety-relevant behaviours in large language models generalise across English, Swahili and Sheng. It investigates how language, comprehension and linguistic context may influence model responses to harmful and harmless requests, and whether observed differences are reflected in the models' internal representations.

The aim is to produce locally relevant, reproducible evidence that can inform more inclusive AI safety evaluation and responsible deployment. The research does not presume that models perform worse in any language or that existing evaluations are inadequate. It seeks to establish where safety behaviour generalises, where it may differ, and what those findings mean for users and institutions in the Global Sout

## Research Question

To what extent do safety-relevant behaviours in large language models generalise across English, Swahili and Sheng, what internal representations correlate with these behaviours, and can targeted interventions mitigate failures under cross-lingual distributional shift?

## Research Objectives

1. **Evaluate behaviour:** Measure safety-related responses across English, Swahili and Sheng using linguistically reviewed prompts.
2. **Examine representations:** Investigate whether model activations contain information associated with safety-relevant behaviours across languages.
3. **Test interventions:** Evaluate whether targeted interventions reduce harmful compliance while preserving appropriate assistance.
4. **Assess robustness:** Examine whether observed results persist under changes in prompts, language variation and evaluation conditions.
5. **Support reproducibility:** Document datasets, methods, limitations and failure cases.

## Research Approach

The programme is organised around five areas:

- Multilingual safety evaluation
- Mechanistic interpretability and representation analysis
- Cross-lingual safety interventions
- Automated red-teaming and robustness testing
- Dataset development and reproducibility

The work will proceed through controlled experiments, documented assumptions and iterative evaluation.

## Languages and Scope

The initial study focuses on:

- English
- Swahili
- Sheng

Sheng is treated as a language variety with meaningful linguistic and contextual variation, not as a direct translation of standard Swahili.

Prompt development will consider naturalness, semantic equivalence and variation between speakers. Linguistic uncertainty and reviewer disagreement will be documented rather than silently resolved.

## Research Principles

- Measure behaviour rather than assume outcomes.
- Distinguish model comprehension from safety behaviour.
- Treat refusal as an observed response, not automatic evidence of safety.
- Separate predictive evidence from causal claims.
- Evaluate safety alongside helpfulness and unnecessary refusal.
- Preserve negative findings, limitations and disagreements.
- Maintain reproducible experiments and transparent documentation.

## Repository Structure

```text
safety-by-measurement/
├── data/
│   ├── raw/
│   └── processed/
├── docs/
├── notebooks/
├── results/
├── src/
├── README.md
└── .gitignore
