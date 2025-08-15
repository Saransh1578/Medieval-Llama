# Medieval-Llama
## Fine-Tuning LLaMA 3.2 3B-Instruct with Unsloth

This repository contains a Jupyter Notebook for fine-tuning the LLaMA 3.2 3B-Instruct model using Unsloth with LoRA (Low-Rank Adaptation) in 4-bit precision. The project uses a custom JSON dataset and formats it into an instruction-tuning style for training.

### Dataset
This model was fine-tuned on a small, custom dataset containing prompts and responses crafted in medieval English. The dataset covers various subjects inspired by the linguistic style, vocabulary, and tone of the Middle Ages, allowing the model to respond in a historically flavored manner.

### What is LoRA?
Instead of retraining the entire model from scratch, LoRA (Low-Rank Adaptation) was used to efficiently fine-tune the base LLaMA 3.2 3B-Instruct model. LoRA adds a small number of trainable parameters on top of the frozen pre-trained weights, significantly reducing GPU memory usage and training time, while still achieving strong performance on the target style and domain.

### Model
You can find and use the fine-tuned model here: https://huggingface.co/Saransh1578/Medieval-3B
