# 🦙 Fine-Tuning Llama 3.2 (3B) — End-to-End Project Summary

## 🚀 Project Overview
This project demonstrates **end-to-end fine-tuning**, **quantization**, and **deployment** of the **Llama 3.2 3B Instruct** model using:
- **Unsloth** for fast, memory-efficient training  
- **QLoRA** for reduced VRAM usage  
- **HuggingFace Datasets** for loading training data  
- **GGUF conversion** for local inference on CPU/Ollama  
- **HuggingFace Hub** for open deployment  

This project is designed to help you understand **practical LLM fine-tuning**, preparing you for real industry roles in LLM engineering.

---

## 📂 Steps in the Pipeline

### 1. **Set Up Environment**
Install Unsloth and dependencies:
- Use GPU runtime  
- Install nightly Unsloth build  
- Import FastLanguageModel  

### 2. **Load Base Model**
Load Llama 3.2 3B (in 4-bit quantization):
- `load_in_4bit=True` minimizes VRAM usage  
- `max_seq_length=2048`  
- Device automatically uses GPU  

This reduces VRAM from **15-18GB → 5-6GB**.

---

## 📚 3. Load Dataset
Use a HuggingFace dataset (custom or public):
- Preprocess into **instruction → response** format  
- Tokenize using model tokenizer  
- Chunk into sequence lengths  

Dataset used:
- A conversational/instruction-tuning dataset  
- Cleaned and aligned with ChatML formatting  

---

## 🎯 4. Apply QLoRA Fine-Tuning
Training method:
- 4-bit quantized base weights (nf4)
- Train only LoRA adapters (low-rank matrices)
- PEFT framework for efficiency  
- Training on GPU with low memory footprint  

Why QLoRA?
- 65–75% less VRAM required  
- No degradation in model quality  
- Perfect for 3B / 7B models  

Training process included:
- LoRA rank = 16 / 32  
- Learning rate ~ 2e-4  
- Epochs = 1–3  
- Flash Attention 2 acceleration  

---

## 📦 5. Save Fine-Tuned Model
Two ways:

### **HF format**

HF → for training + HF Hub  
GGUF → for CPU inference & Ollama launch  

---

## 🔄 6. Convert (Optional)
If the model was saved in HF format, convert to GGUF using:
- llama.cpp  
- q4_k_m quantization  

This makes it runnable on:
- CPU laptops  
- Android  
- WebLLM  
- Ollama  

---

## ☁️ 7. Upload to Hugging Face Hub
Steps:
1. `login()` using HF token  
2. Create repository (`create_repo()`)  
3. Upload folder (`upload_folder()`)  
4. For GGUF, upload single file (`upload_file()`)

Your model becomes deployable via:
- **HF Inference API**
- **Text Generation Inference**
- **Spaces**
- **Gradio UI**

---

## 🎮 8. Deployment Options
You can run your fine-tuned model in:

### **Free**
- HuggingFace Spaces (CPU)  
- Local CPU via llama.cpp  
- Ollama  
- Kaggle Notebooks  

### **Paid**
- HuggingFace TGI GPU  
- Together.ai / Groq / Replicate  


## 🏁 Final Summary
You successfully implemented an **end-to-end LLM fine-tuning workflow**:
- Loaded Llama 3.2 3B  
- Applied QLoRA training  
- Saved and converted model  
- Deployed to HuggingFace  

