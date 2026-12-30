# Protein Function Prediction from Sequence

### CO5530 / CO549 – Computational Bioengineering | 2026/2027

**Machine Learning Approaches for Protein Function Prediction Using Biological Sequence Representations**

---

## About the Project

Proteins play essential roles in almost every biological process. Understanding their biological functions is important in computational biology and bioinformatics.

Although determining a protein's amino acid sequence is relatively straightforward, identifying its precise biological function remains a challenging task.

This project explores machine learning approaches to predict protein functions directly from amino acid sequences by investigating different sequence representation techniques and their impact on classification performance.

The research focuses on comparing traditional sequence-based representations with distributed vector representations and investigating the effects of amino acid alphabet reduction.

## Research Objectives

- Investigate machine learning approaches for predicting protein functions from amino acid sequences.
- Implement and evaluate a Bag-of-Trigrams representation.
- Investigate distributed vector representations using ProtVec.
- Compare different sequence representation techniques.
- Evaluate the dimensionality reduction approach through amino acid alphabet reduction.
- Analyse the performance of different classification algorithms.

## Proposed Methodology

The project will investigate the following approaches:

### 1. Bag-of-Trigrams Representation

Represent protein sequences using the frequencies of overlapping three-amino-acid segments (trigrams).

### 2. Distributed Vector Representation (ProtVec)

Explore distributed numerical representations of protein sequences inspired by natural language processing techniques.

### 3. Amino Acid Alphabet Reduction

Investigate grouping amino acids according to their chemical properties to reduce the representation dimensionality.

### 4. Classification Models

Evaluate suitable machine learning classifiers, including:

- Support Vector Machine (SVM)
- Multi-Layer Perceptron (MLP)
- Logistic Regression

### 5. Performance Evaluation

Compare the approaches using appropriate evaluation metrics, including:

- Accuracy
- Precision
- Recall
- F1-score

The final evaluation will follow the requirements of the selected TAPE benchmark tasks.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| NumPy | Numerical computing |
| Pandas | Data processing |
| Scikit-learn | Machine learning |
| Gensim | Distributed word representations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Research experiments |
| Git & GitHub | Version control and collaboration |

## Project Structure

```text
protein-function-from-sequence/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│
├── src/
│   ├── preprocessing/
│   ├── representations/
│   ├── models/
│   └── utils/
│
├── experiments/
│
├── results/
│   ├── figures/
│   └── metrics/
│
├── reports/
│
├── docs/
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Research References

1. Asadi, B. and Niranjan, M. (2019). *Representation-Dimensionality Trade-off in Biological Sequence-Based Inference.*

2. Asgari, E. and Mofrad, M. R. (2015). *Continuous Distributed Representation of Biological Sequences for Deep Proteomics and Genomics.*

3. Rao, R. et al. (2019). *Evaluating Protein Transfer Learning with TAPE.*

## Project Progress

- [ ] Research paper review
- [ ] Dataset selection and exploration
- [ ] Data preprocessing
- [ ] Bag-of-Trigrams implementation
- [ ] ProtVec implementation
- [ ] Amino acid alphabet reduction
- [ ] Classification experiments
- [ ] Performance comparison
- [ ] Final evaluation and documentation

## Team

**Course:** CO5530 / CO549 – Computational Bioengineering

**Academic Year:** 2026/2027

**Institution:** Department of Computer Engineering, Faculty of Engineering, University of Peradeniya.

**Team Members:**

- E22036 Aamir MN.
- E22014 Hafees MKH.
- E22034 Assadh MAM.
- E22035 Ayyash MFM.
- E22373 Sharmilan L.

## Acknowledgements

This project is conducted as part of the CO5530/CO549 Computational Bioengineering course at the University of Peradeniya.

---

*Academic research project – 2026/2027.*
