# Brand Onboarding Document Generator

## Overview
This project builds an AI-assisted workflow for generating a structured brand onboarding questionnaire for wholesale distribution teams. It combines prompt engineering, lightweight retrieval, LLM judging, and document generation to produce a polished PDF and HTML form called **Brand Data Gathering**.

## Features
- AI-assisted generation of a brand readiness questionnaire
- Retrieval-style grounding using external reference information
- Judge-model feedback loop for quality improvement
- PDF and HTML outputs
- Excel log of generated content and evaluation steps
- Architecture diagram included

## Project structure
```text
notebooks/     End-to-end generation notebook
docs/          Generated PDF, HTML preview, and architecture diagram
data/          Generation/evaluation log workbook
.env.example   API key placeholders
requirements.txt
```

## Installation
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
playwright install
```

## Usage
Set your API key as an environment variable or Colab secret:
```bash
export DEEPSEEK_API_KEY="your_api_key_here"
```

Then run:
```bash
jupyter notebook notebooks/brand_onboarding_document_generator.ipynb
```

## Technologies used
Python, OpenAI-compatible API client, DeepSeek, Hugging Face datasets, pandas, ReportLab, WeasyPrint, Playwright.

## Suggested portfolio improvement
Add one screenshot of the generated PDF and a short demo GIF showing notebook input → PDF output.
