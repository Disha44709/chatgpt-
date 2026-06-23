# SoC: ChatGPT from Scratch (Progress till Week 4)

## Overview

This repository documents my learning journey in the **ChatGPT from Scratch Summer of Code (SoC)** project up to **Week 4**. The objective of this phase was to build the mathematical and conceptual foundation required to understand how modern Large Language Models (LLMs) such as ChatGPT work.

Unlike a typical development project, the first four weeks focused on acquiring the prerequisites needed to eventually build and train language models. The emphasis was on understanding data handling, numerical computation, visualization, neural networks, optimization, and backpropagation rather than developing a final application.

The contents of this repository include notes, experiments, practice implementations, visualizations, and conceptual explanations created while studying these topics.

---

## Learning Roadmap Covered

### Week 1: Data Science Foundations

The first week focused on becoming comfortable with the tools that form the backbone of machine learning workflows.

#### Python Refresher

Revisited important Python concepts including:

* Variables and data types
* Lists, tuples, dictionaries, and sets
* Functions and modules
* Object-oriented programming basics
* File handling
* Exception handling
* List comprehensions
* Working with external libraries

#### NumPy

Learned how numerical computation is performed efficiently using arrays.

Topics covered:

* Creating arrays
* Array indexing and slicing
* Array reshaping
* Broadcasting
* Vectorized operations
* Mathematical functions
* Statistical operations
* Matrix multiplication
* Performance advantages over Python lists

Key takeaway:

NumPy enables fast numerical computation by storing data in contiguous memory blocks and performing operations at the C level, making it essential for machine learning applications.

#### Pandas

Studied data manipulation and analysis using DataFrames.

Topics covered:

* Creating DataFrames
* Reading datasets
* Data inspection
* Handling missing values
* Filtering and querying data
* Grouping and aggregation
* Sorting
* Feature selection
* Data cleaning workflows

Key takeaway:

Real-world machine learning models are only as good as the data they are trained on. Pandas provides powerful tools for cleaning and preparing datasets.

#### Matplotlib

Learned data visualization fundamentals.

Topics covered:

* Line plots
* Scatter plots
* Histograms
* Bar charts
* Labels and legends
* Figure customization
* Multiple plots
* Data interpretation through visualization

Key takeaway:

Visualization helps identify trends, anomalies, and patterns in data before model training begins.

---

## Week 2–3: Neural Networks

The second and third weeks focused on understanding how neural networks learn patterns from data.

### Introduction to Neural Networks

Studied the motivation behind neural networks and their relationship with biological neurons.

Topics covered:

* Artificial neurons
* Inputs and outputs
* Weighted connections
* Bias terms
* Network architectures

### Perceptrons

Learned the simplest form of a neural network.

Topics covered:

* Linear decision boundaries
* Binary classification
* Weighted sums
* Threshold activation

Limitations explored:

* Inability to solve non-linearly separable problems such as XOR

### Activation Functions

Studied the importance of introducing non-linearity into neural networks.

Functions explored:

* Sigmoid
* Tanh
* ReLU
* Leaky ReLU

Understanding gained:

Without activation functions, deep neural networks collapse into simple linear models regardless of depth.

### Forward Propagation

Learned how information flows through a neural network.

Process studied:

1. Input enters network
2. Weighted sums are calculated
3. Activation functions are applied
4. Outputs are generated
5. Predictions are obtained

### Loss Functions

Understood how models measure prediction error.

Concepts covered:

* Prediction vs actual value
* Error measurement
* Cost functions
* Optimization objectives

Importance:

Loss functions provide a quantitative measure of how well a model is performing.

### Gradient Descent

Studied how neural networks improve their performance.

Topics covered:

* Optimization
* Learning rate
* Direction of steepest descent
* Minimization of loss

Understanding gained:

Gradient descent iteratively adjusts model parameters to reduce prediction error.

### Deep Neural Networks

Expanded from single-layer networks to multiple hidden layers.

Topics covered:

* Hidden layers
* Feature extraction
* Representation learning
* Hierarchical pattern recognition

Key takeaway:

Deeper networks learn increasingly abstract representations of data.

---

## Week 4: Backpropagation

The fourth week focused on understanding the core learning mechanism behind neural networks.

### Why Backpropagation?

A neural network must determine:

* Which weights contributed to an error
* By how much each weight should change
* How to update millions of parameters efficiently

Backpropagation solves this problem.

### Chain Rule

Studied the mathematical foundation used in backpropagation.

Understanding gained:

Changes in the final loss can be traced backward through every operation in the network using derivatives.

### Computing Gradients

Learned how gradients indicate:

* Direction of improvement
* Magnitude of parameter updates

Interpretation:

* Positive gradient → decrease weight
* Negative gradient → increase weight
* Larger gradient → larger adjustment

### Weight Updates

Studied the update rule:

Weight = Weight − Learning Rate × Gradient

Understanding gained:

Neural networks learn by repeatedly adjusting weights based on calculated gradients.

### Learning Process

Complete training cycle studied:

1. Forward propagation
2. Prediction generation
3. Loss calculation
4. Backpropagation
5. Gradient computation
6. Weight updates
7. Repeat

This iterative process enables neural networks to gradually improve performance over time.

### Practical Insights

By the end of Week 4, I developed an understanding of:

* How neural networks make predictions
* How errors are measured
* How gradients are computed
* How weights are updated
* Why backpropagation is essential
* How learning occurs during training

---

## Key Concepts Learned

### Data Science

* Data preprocessing
* Data cleaning
* Data visualization
* Numerical computation

### Mathematics for Deep Learning

* Functions
* Derivatives
* Gradients
* Optimization concepts

### Neural Networks

* Neurons
* Layers
* Activation functions
* Forward propagation
* Loss functions

### Learning Algorithms

* Gradient descent
* Backpropagation
* Parameter optimization

---

## Repository Contents

This repository contains:

* Learning notes
* Topic summaries
* Concept explanations
* Practice implementations
* Experiments performed while studying
* Visualizations and graphs
* Reference material used during learning

---

## Reflection

The first four weeks established the theoretical foundation required for building modern AI systems. While no end-to-end model has been developed yet, the concepts covered are fundamental to understanding how neural networks and large language models operate internally.

The knowledge gained during these weeks prepares the groundwork for subsequent stages involving PyTorch, model implementation, training workflows, and eventually building a GPT-style language model from scratch.
