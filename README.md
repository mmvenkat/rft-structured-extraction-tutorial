# Reinforcement Fine-Tuning Tutorial: Structured Data Extraction

This repository accompanies the InfoQ article "A Practitioner's Guide to Reinforcement Fine-Tuning for Enterprise LLMs."

## What You'll Build

A structured data extraction pipeline that converts unstructured customer messages into JSON using:
- **SFT (Supervised Fine-Tuning)** to establish baseline capabilities
- **GRPO (Group Relative Policy Optimization)** to optimize for extraction accuracy

## Quick Start

### Option 1: Google Colab
1. Open the notebook in Colab: [Open in Colab](https://colab.research.google.com/)
2. Upload `rft_structured_extraction_tutorial.ipynb`
3. Set runtime to **T4 GPU** (Runtime → Change runtime type → T4)
4. Run all cells

### Option 2: Amazon SageMaker Studio Lab
1. Sign up at [SageMaker Studio Lab](https://studiolab.sagemaker.aws/)
2. Upload the notebook
3. Select GPU runtime
4. Run all cells

## Requirements

- Free T4 GPU (16GB VRAM)
- No API keys needed
- ~1 hour runtime

## What's Included

```
├── rft_structured_extraction_tutorial.ipynb  # Complete tutorial notebook
├── README.md                                  # This file
└── requirements.txt                           # Python dependencies
```

## Key Concepts Covered

1. **SFT vs RFT decision framework** — when to use which
2. **GRPO training** — reinforcement learning without a reward model
3. **Multi-component reward functions** — JSON validity, schema compliance, field accuracy
4. **Evaluation strategies** — detecting reward hacking

## Example

**Input:**
```
Hi, I'd like to order 3 blue widgets. My name is Sarah Chen and 
I need them delivered to 123 Main St by next Friday. Thanks!
```

**Output:**
```json
{
  "customer_name": "Sarah Chen",
  "product": "blue widgets",
  "quantity": 3,
  "address": "123 Main St",
  "delivery_date": "next Friday"
}
```

## Stack

- **Model:** Qwen 2.5 0.5B-Instruct
- **Training:** Hugging Face TRL (SFTTrainer, GRPOTrainer)
- **Efficiency:** LoRA (PEFT)

## License

MIT

## Author

Venkatesh Sreenivas — Principal Engineer specializing in ML infrastructure and LLM systems.
