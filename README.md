# Deep Learning Learning Journey

## 1. Motivation

I started learning deep learning because traditional machine learning has clear limitations in automatic feature extraction, generalization ability, and modeling complex nonlinear relationships.

When dealing with data such as images, time series, and other high-dimensional inputs, more powerful parameterized functions are required to model the mapping between variables.

Therefore, I wanted to understand how deep learning achieves automatic feature extraction and hierarchical representation learning, and how it enables effective modeling in areas such as computer vision, natural language processing, and knowledge graphs.

---

## 2. What I implemented

I have implemented or studied the following models:

- Linear Regression / Softmax (understanding how loss functions quantify model performance)
- MLP (basic backpropagation and gradient descent)
- CNN (learning local receptive fields and extracting local features)
- RNN (introducing temporal modeling)
- Transformer (multi-head attention for global dependency modeling)

---

## 3. Key Insights

### (1) What is deep learning essentially doing?

Deep learning is essentially learning a complex mapping between inputs and outputs.  
This requires the ability to automatically extract and abstract features, build deep hierarchical representations, and capture global structures in data.

---

### (2) What problems do different models solve?

- MLP: general nonlinear function approximation and parameter update via backpropagation  
- CNN: capturing local patterns in grid-structured data (e.g., images)  
- ResNet: addressing the vanishing gradient problem in deep networks  
- RNN: modeling temporal dependencies in sequential data  
- Transformer: handling long-range dependencies through attention mechanisms  

---

### (3) What is the essence of training?

The training of deep learning models is essentially optimizing a loss function through gradient-based methods (e.g., gradient descent).

---

### (4) Limitations of deep learning

- Deep learning is strong at feature extraction and modeling complex relationships  
- However, it is not well-suited for long-term decision-making or sequential optimization problems  

---

## 4. Problems & Failures

- Difficulty in tuning initial hyperparameters such as learning rate and batch size  
- Models perform well on simple image data, but fail on slightly modified inputs, indicating clear overfitting  
- Training instability: increasing training iterations sometimes led to worse generalization  

At first, I thought this was due to insufficient model depth or lack of feature abstraction.  
Later, I realized it was caused by overfitting, where the model started to memorize the data instead of learning general patterns.

---

## 5. Future Work

- Further study computational efficiency in deep learning  
- Explore how different data structures affect representation learning  
- Apply deep learning models to better understand and explain real-world problems  
