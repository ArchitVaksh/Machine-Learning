# AI Fundamentals

## Lesson 1 - What is Artificial Intelligence?

### What is AI?

Artificial Intelligence (AI) is the field of making machines perform tasks that normally require human intelligence.

Examples:
- Playing chess
- Understanding language
- Recognizing images
- Answering questions

---

## AI Hierarchy

Artificial Intelligence
│
├── Rule-Based AI
│
└── Machine Learning
      │
      └── Deep Learning
            │
            └── Large Language Models (LLMs)

---

## Rule-Based Programming

Traditional programming follows:

Rules + Data
        ↓
     Answer

The programmer writes all the rules.

---

## Machine Learning

Machine Learning follows:

Data + Correct Answers
           ↓
   Learning Algorithm
           ↓
         Model

Instead of writing rules, we provide examples and let the model learn patterns.

---

## Training

Training is the process of improving a model by adjusting its parameters (weights).

The dataset does NOT change.

The code does NOT change.

Only the model's parameters change.

---

## Loss

Loss tells the model how wrong its prediction is.

High Loss → Poor prediction

Low Loss → Good prediction

The objective of training is to reduce the loss.

---

## Training Loop

Dataset
   ↓
Prediction
   ↓
Calculate Loss
   ↓
Update Parameters
   ↓
Repeat

## My Understanding

A machine does not learn by changing its code.

It learns by changing millions (or billions) of parameters based on how much loss it gets after making predictions.