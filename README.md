# 🎓 Personalized Learning Pathways Using Machine Learning

## Project Details

- **Name:** Manjula Subramanian
- **Institution:** CMR Institute of Technology (CMRIT)
- **Location:** Bengaluru, Karnataka, India
- **Domain:** Artificial Intelligence and Machine Learning
- **Application Area:** Intelligent Education and Personalized Learning

## 🎯 Project Overview

Personalized Learning Pathways is a machine learning-based educational recommendation system designed to assist learners in identifying suitable online courses based on their interests, skill levels, learning preferences, and career objectives.

The framework integrates course information from multiple online learning platforms, including Coursera, edX, NPTEL, and Udemy, to provide intelligent course recommendations and structured learning pathways.

## 📌 Project Objectives

- Integrate and preprocess course datasets from multiple online learning platforms.
- Predict course difficulty levels using machine learning techniques.
- Generate personalized learning pathways based on learner profiles.
- Implement semantic content-based course recommendations.
- Integrate collaborative filtering and content-based techniques for hybrid recommendations.
- Develop an interactive web application for course discovery and recommendation.

## 🚀 Key Features

- Multi-platform course integration
- Automated data cleaning and preprocessing
- Course difficulty prediction
- Personalized course recommendations
- Semantic similarity-based recommendations
- Hybrid recommendation system
- Cold-start recommendation support
- Interactive Streamlit dashboard
- Course filtering based on individual preferences

## 📊 Datasets Used

| Dataset | Description |
|---|---|
| Coursera | Professional and academic courses |
| edX | University-level online courses |
| NPTEL | Engineering, science and technology courses |
| Udemy | Professional development and skill-based courses |

Course metadata includes titles, descriptions, difficulty levels, categories, ratings, pricing, and other available attributes.

## 🧠 Algorithms and Techniques

| Algorithm | Application |
|---|---|
| TF-IDF | Text feature extraction |
| Linear Support Vector Classifier | Course difficulty classification |
| Sentence-BERT | Semantic course embeddings |
| Cosine Similarity | Content-based recommendations |
| K-Nearest Neighbors | Similar course retrieval |
| Non-negative Matrix Factorization (NMF) | Collaborative filtering |
| K-Means | Course clustering |
| LightGBM | Optional recommendation reranking |
| Hybrid Ensemble | Personalized course recommendations |

## ⚙️ System Methodology

1. Course data collection
2. Data cleaning and normalization
3. Feature extraction and transformation
4. Course difficulty classification
5. Semantic embedding generation
6. Content-based and collaborative filtering
7. Hybrid recommendation generation
8. Personalized learning pathway construction
9. Web-based visualization and deployment

## 📈 Model Performance

The existing baseline difficulty classification model reports the following performance:

| Performance Metric | Value |
|---|---:|
| Classification Accuracy | 75.10% |
| Macro F1-Score | 74.56% |
| Classification Model | LinearSVC |
| Difficulty Categories | 3 |

The three difficulty categories are Beginner, Intermediate, and Advanced.

Recommendation performance can be further evaluated using Precision@K, Recall@K, Mean Reciprocal Rank (MRR), and Normalized Discounted Cumulative Gain (NDCG).

## 🛠️ Technologies Used

- Python
- Scikit-learn
- Pandas
- NumPy
- SentenceTransformers
- LightGBM
- Streamlit
- Joblib
- Git and GitHub

## 💻 Installation and Execution

### Install Dependencies

```bash
pip install -r ml/requirements-ml.txt
```

### Merge Course Datasets

```bash
python ml/merge_datasets.py
```

### Train the Classification Model

```bash
python ml/train.py --csv_path Data/processed/all_courses_merged.csv --out_dir ml/outputs --target_class difficulty
```

### Launch the Web Application

```bash
streamlit run app/streamlit_app.py
```

## 🔮 Future Enhancements

- Adaptive learning pathways using reinforcement learning
- Explainable AI-based course recommendations
- Skill-gap identification and career-oriented recommendations
- Large Language Model integration
- Real-time learner progress monitoring
- Multilingual course recommendations
- Integration with institutional learning management systems

## 👤 Project Affiliation

**Manjula Subramanian**

CMR Institute of Technology (CMRIT)

Bengaluru, Karnataka, India

## 📄 License and Attribution

This project follows the licensing terms of the original repository. The original MIT License, copyright notices, and contributor acknowledgments are retained where applicable.

## 🙏 Acknowledgments

- CMR Institute of Technology (CMRIT), Bengaluru
- Original project developers and contributors
- Coursera, edX, NPTEL, and Udemy
- Open-source artificial intelligence and machine learning community
