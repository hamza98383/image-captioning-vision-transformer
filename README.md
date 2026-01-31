# 🖼️ Image Captioning using Vision Transformers (ViT)

A deep learning system that generates descriptive textual captions for images by combining Computer Vision and Natural Language Processing. This project utilizes a hybrid Transformer-based architecture to achieve high-quality results on the Flickr8k dataset.

---

## 📌 Project Overview

This project implements an end-to-end Image Captioning pipeline developed as part of the **COMP1818 – Applied Machine Learning** module at the **University of Greenwich**. Unlike traditional CNN-RNN models, this system leverages a **Vision Transformer (ViT)** as the encoder and a custom **Transformer Decoder** for caption generation.

The model identifies objects and their relationships within an image to produce coherent, context-aware descriptions.

---

## 📂 Dataset Information

The model was trained and evaluated using the **Flickr8k Dataset**. This dataset is a popular benchmark for sentence-based image description, consisting of 8,000 images each paired with five different captions.

* **Images:** 8,000 diverse images showing people and animals in various scenes.
* **Captions:** Each image has 5 distinct descriptions to capture different aspects of the visual content.
* **Download Link:** You can download the dataset from Kaggle here: [Flickr8k Dataset on Kaggle](https://www.kaggle.com/datasets/adityajn105/flickr8k)

---

## ✨ Key Features & Technical Workflow

### 🛠️ Hybrid Transformer Architecture
* **Encoder:** Utilizes a **frozen pre-trained ViT-B/16 model** to extract high-dimensional visual feature vectors.
* **Decoder:** A multi-head attention Transformer decoder built from scratch and trained to predict tokens sequentially.
* **Advanced Decoding:** Implements both **Greedy Search** and **Beam Search ($k=3$)**; Beam Search resulted in a 10.8% improvement in BLEU-4 scores compared to greedy decoding.

### 🧠 Optimization & Evaluation
* **Bayesian Optimization:** Used **Optuna** to perform 100 trials for hyperparameter tuning, optimizing learning rates, dropout, and embedding dimensions.
* **Interpretability:** Integrated **ViT-based Attention Heatmaps** to visualize which image regions the model focuses on when generating specific words.
* **Data Preprocessing:** Handled text tokenization, vocabulary mapping, and image transformations (resizing to 224x224).

---

## 📊 Final Performance Metrics (Flickr8k)

| Metric | Baseline (Greedy Search) | Optimised (Beam Search) |
| :--- | :--- | :--- |
| **BLEU-4** | 0.1671 | **0.1852** |
| **METEOR** | 0.1821 | **0.1941** |
| **CIDEr** | 0.4165 | **0.4635** |

---

## 🧱 Technologies & Tools
* **Deep Learning:** PyTorch, Transformer Architectures (ViT)
* **Optimization:** Optuna (Bayesian Optimization)
* **Data Science:** Pandas, NumPy, Matplotlib
* **Computer Vision:** Torchvision, PIL
* **Evaluation Metrics:** NLTK, Pycocoevalcap

---

## 👤 Author
**Hamza Ali Khan** 🎓 BSc (Hons) Computer Science with Artificial Intelligence  
🏫 University of Greenwich

🔗 [LinkedIn](https://www.linkedin.com/in/hamza-ali-khan-69116820b/) | [GitHub](https://github.com/hamza98383)

---
*Note: This repository is for academic and portfolio purposes. It demonstrates the application of transformer models in multimodal learning tasks.*
