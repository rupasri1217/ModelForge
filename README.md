<div align="center">

# ModelForge
### Machine Learning Experimentation Workbench

Design. Train. Evaluate. Optimize.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

---

## Overview
ModelForge is a machine learning experimentation project designed to bring neural network architecture design, dataset preparation, model training, performance evaluation and experiment comparison into a unified visual workbench.

## Problem Statement
Machine learning experimentation often involves multiple notebooks, scripts, configuration files and visualization tools. This fragmentation makes it difficult to compare models consistently, track changes and understand how architectural choices affect results. ModelForge aims to streamline this process through a structured, reproducible experimentation workflow.

## Objectives
- Simplify visual neural network design and prototyping.
- Organize datasets, model configurations and training experiments.
- Enable consistent evaluation and comparison of model performance.
- Explore practical applications such as predictive maintenance.

## Product Design
| Module | Purpose |
|---|---|
| 🧩 Visual Model Builder | Construct neural network architectures using configurable layers |
| 💻 PyTorch Code Generation | Convert visual architectures into Python model definitions |
| 📁 Dataset Management | Import, preprocess and split datasets for experiments |
| ⚙️ Training Configuration | Configure optimizers, learning rates, epochs and batch sizes |
| 📈 Training Visualization | Inspect loss curves and model performance across epochs |
| 🧪 Experiment Tracking | Record model configurations, hyperparameters and run results |
| 📊 Model Evaluation | Compare task-appropriate metrics, including accuracy, precision, recall, F1 and error measures |
| 🔬 Model Inspection | Examine tensor dimensions, parameters and intermediate outputs |
| 🏭 Predictive Maintenance | Explore machine learning for identifying equipment failure risk |
| 📄 Experiment Export | Generate reproducible configuration and evaluation reports |

## System Architecture
The proposed design integrates a React and TypeScript visual interface with a FastAPI backend. PyTorch provides the model-building and training capabilities, while experiment management organizes dataset configurations, metrics, training results and model artifacts.

```mermaid
flowchart TD
    U[ML Engineer or Researcher] --> V[Visual Workbench]
    V --> G[Model Graph and Configuration]
    V --> D[Dataset Management]
    G --> API[FastAPI Backend]
    D --> API
    API --> P[PyTorch Model]
    P --> T[Training and Validation]
    T --> E[Evaluation Engine]
    E --> X[Experiment Records]
    X --> C[Comparison Dashboard]
    C --> U
```

## Experiment Workflow
1. Choose a dataset and define the prediction task.
2. Prepare training, validation and test splits.
3. Design a neural network or select a baseline model.
4. Configure training parameters and run an experiment.
5. Evaluate the model using task-appropriate metrics.
6. Compare experiments under consistent dataset and evaluation conditions.
7. Review performance trade-offs and export the experiment configuration and results.

## Practical Use Case
An ML engineer investigating equipment failure prediction can compare alternative model architectures using sensor readings. By tracking training configurations, validation results and held-out test metrics, the engineer can assess which experiments provide useful predictive performance before considering real-world deployment.

## Evaluation Methodology
| Task | Example metrics |
|---|---|
| Classification | Accuracy, precision, recall, F1-score, confusion matrix |
| Regression | MAE, MSE, RMSE, R² |
| Training efficiency | Training time, convergence, parameter count |
| Generalization | Validation and held-out test performance |

## Technology Stack
- **Frontend:** React, TypeScript, React Flow
- **Backend:** Python, FastAPI
- **Deep learning:** PyTorch, TorchLens
- **Data and evaluation:** NumPy, pandas, scikit-learn
- **Infrastructure:** Docker, Git

## Design Principles
- Reproducible experiments and consistent evaluation
- Clear separation of training, validation and test data
- Modular architecture and reusable model components
- Transparent reporting of model limitations
- Evidence-based model selection rather than isolated accuracy claims

## Target Users
Machine learning engineers, AI researchers, data scientists and students exploring deep learning architectures and applied ML experimentation.

---

## Source Attribution & License
Foundation: [DL-Playground](https://github.com/dsgiitr/DL-Playground) by DSG and SDSLabs, IIT Roorkee. The original MIT license, copyright notices and source history are retained. Refer to the upstream repository for its setup instructions.
