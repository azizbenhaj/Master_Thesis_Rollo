# 🔍 Curve-Based Similarity Learning for Laser Machining Tools

This repository contains the implementation of my Master’s thesis at EPFL (Data Science), focused on improving similarity search for industrial laser machining tools.

## 📌 Overview

The goal of this project is to identify **geometrically and functionally similar tools** in order to:
- Reduce redundant designs  
- Reuse validated manufacturing strategies  
- Accelerate engineering workflows  

The work extends an initial hybrid search system (parameter filtering + image-based refinement) by introducing **fine-grained curve-level analysis** and **learned similarity functions**.

## 🚀 Key Contributions

- Custom dataset with expert similarity annotations  
- Transition from whole-tool to **curve-level representations**  
- Metric learning approaches:
  - Rank-aware contrastive learning  
  - Triplet-based regression  
- Evaluation across multiple perspectives:
  - Clustering  
  - Binary similarity prediction  
  - Ranking metrics (nDCG, gMRR)

## 📈 Results

- Rank-aware metric learning significantly improves retrieval performance  
- Preserving **ordinal similarity information** is crucial  
- Classical descriptors and binary contrastive losses are outperformed  
- Data augmentation provides limited benefit in this domain  

## 🧩 Tech Stack

- Python  
- PyTorch  
- NumPy / Pandas  
- Scikit-learn  

## 📂 Project Structure
