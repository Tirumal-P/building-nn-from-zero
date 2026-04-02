# Neural Networks from Scratch (Zero to Hero)

This repository showcases my implementations of core deep learning concepts built from first principles, inspired by Andrej Karpathy’s *Neural Networks: Zero to Hero* series.

I begin by implementing neural network fundamentals from scratch (including backpropagation), and then transition to using PyTorch to build scalable models—bridging theory with real-world machine learning workflows.

---

## 🚀 Key Highlights

- Built an **automatic differentiation engine** from scratch (no frameworks)
- Implemented **probabilistic and neural language models**
- Developed a **multi-layer perceptron (MLP)** using PyTorch
- Demonstrated strong understanding of **neural network internals and training dynamics**

---

## 🧠 Technical Skills Demonstrated

- Python
- PyTorch (tensors, model training, optimization)
- Backpropagation & computational graphs
- Neural networks (MLP, embeddings)
- Probability & statistics (log-likelihood, sampling)

---

## 📚 Projects

### 1. Autograd Engine (Micrograd-style)

A minimal automatic differentiation engine that constructs a computational graph and performs backpropagation.

**Features:**
- Scalar-based computation graph
- Automatic gradient computation via chain rule
- Topological sorting for backward pass

**Concepts:** Backpropagation, chain rule, graph traversal

---

### 2. Bigram Language Model

A probabilistic model that predicts the next character based on the previous one.

**Features:**
- Frequency-based probability matrix
- Log-likelihood loss computation
- Sampling-based text generation

**Concepts:** Probability distributions, generative modeling and also implemented using Neural network

---

### 3. Multi-Layer Perceptron (MLP) (trigram model)

A neural network trained on character sequences using previous two characters and using embeddings and fully connected layers.

**Features:**
- Implemented core ideas manually, then extended using PyTorch
- Embedding lookup table
- Hidden layers with non-linear activations
- Softmax output layer
- Gradient-based optimization

**Concepts:** Neural networks, embeddings, optimization, PyTorch

---

## 📈 What I Learned

- How backpropagation works under the hood (beyond framework abstractions)
- How neural networks transform data layer by layer
- The relationship between probability theory and machine learning
- How modern frameworks like PyTorch implement these concepts efficiently

---

## 🔧 Future Improvements

- Extend to trigram and transformer-based models
- Add training visualizations (loss curves, gradients)
- Optimize performance using vectorized operations
- Deploy a simple demo app for text generation

---

## 🙏 Acknowledgment

Inspired by Andrej Karpathy’s *Neural Networks: Zero to Hero* series.  
All implementations in this repository are my own.

---

## 📌 Why This Project Matters

This project demonstrates my ability to:
- Build machine learning systems from first principles
- Understand and implement backpropagation
- Transition from theory to production-grade tools like PyTorch
