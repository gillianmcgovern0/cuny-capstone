# cuny-capstone

This repo (Hugging Face Space) is where the files are located: https://huggingface.co/spaces/gillianmcgovern0/cuny-capstone-v2/tree/main

This is for the research project: Analyzing TIME Magazine Cover Design with CNNs and Claude

Developed a multimodal machine learning model using PyTorch and a pre-trained ResNet-50 CNN (Convolutional Neural Network) model and Claude model which created robust, complex design features of TIME magazine cover images, improving upon existing research of using a simple CNN model for design analysis. Claude has not been used very much for creative insights research, and this type of model could assist design teams in the real world.

HF Space folder break down:

`scripts`:
*  Python script that uploaded locally saved images to a Hugging Face image dataset

  `notebooks`:
*  `CNN_model`: Notebooks that created the CNN model (basic model) and cluster creation
*  `CNN_and_claude_model`: Notebooks that created the Claude image features and the final combined model (including cluster creation)
