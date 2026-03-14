# cuny-capstone

This repo (Hugging Face Space) is where the files are located: https://huggingface.co/spaces/gillianmcgovern0/cuny-capstone-v2/tree/main

This is for the research project: Analyzing TIME Magazine Cover Design with CNNs and Claude

Designed and implemented a multimodal machine learning model using PyTorch that pairs ResNet-50's low-level visual feature extraction with Claude's capacity for art direction, layout analysis, and thematic interpretation to study design patterns across TIME magazine covers. The model advances beyond conventional CNN-only approaches, demonstrating a novel and practical application of LLMs in creative design research.

HF Space folder break down:

`scripts`:
*  Python script that uploaded locally saved images to a Hugging Face image dataset

  `notebooks`:
*  `CNN_model`: Notebooks that created the CNN model (basic model) and cluster creation
*  `CNN_and_claude_model`: Notebooks that created the Claude image features and the final combined model (including cluster creation)
