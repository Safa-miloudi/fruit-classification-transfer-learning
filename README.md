# 🍎 Fresh vs. Rotten Fruit Classifier (Transfer Learning)

This project implements a Deep Learning model capable of classifying fruits as either **fresh** or **rotten** across three categories: Apples, Bananas, and Oranges (6 classes total).

It utilizes **Transfer Learning** by leveraging a pre-trained **VGG16** model (trained on ImageNet) to achieve high accuracy (>92%) with a relatively small dataset.

## 🚀 Features
* **Architecture**: VGG16 (Pre-trained Feature Extractor) + Custom Dense Head.
* **Technique**: Transfer Learning & Fine-Tuning.
* **Data Augmentation**: Random rotations, flips, and color jittering to improve generalization.
* **Framework**: PyTorch & Torchvision.

## 📂 Dataset
The dataset consists of images of fruits divided into 6 classes:
1.  Fresh Apples
2.  Fresh Bananas
3.  Fresh Oranges
4.  Rotten Apples
5.  Rotten Bananas
6.  Rotten Oranges

*(Note: If cloning this repo, download the dataset from Kaggle "Fruits Fresh and Rotten for Classification" and place it in the `data/` folder).*

## 🧠 How it Works
1.  **Freeze**: The VGG16 base layers are frozen to retain their feature extraction capabilities (identifying edges, textures, shapes).
2.  **Train Head**: We train *only* the new custom classifier layers on our fruit dataset.
3.  **Fine-Tune**: Finally, we unfreeze the base layers and train the whole model with a very low learning rate (`1e-5`) to adapt the specific feature extraction to fruits.

## 🛠️ Usage
1.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
2.  Run the notebook `fruit_classifier.ipynb`.

## 📜 Credits
Completed as part of the **NVIDIA Deep Learning Institute (DLI)** Fundamentals course.
