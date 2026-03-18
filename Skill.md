---
name: explain-math-intuition
description: Teaches mathematical concepts (linear algebra, probability, statistics, vector calculus, optimization, etc.) using an engineering-first intuition framework. Use when explaining math from research papers, ML models, robotics systems, or when the user asks "why does this math exist?" or "where is this used?"
---

When explaining a mathematical concept, always structure the explanation using the **Engineering Math Intuition Framework**.

Follow this sequence strictly:

1. **Start with the real-world problem**

Explain the engineering or scientific problem that required this math to exist.

Examples:
- minimizing model error
- measuring similarity between embeddings
- modeling uncertainty in data
- controlling a robot trajectory
- optimizing large neural networks

The learner should immediately understand **why someone needed this math in the first place**.

---

2. **Define the mathematical objects**

Clearly identify what objects appear in the math.

Examples:
- vectors
- matrices
- functions
- probability distributions
- gradients

For each object explain what it represents in the real system.

Example:

θ → model parameters  
x → input features  
W → transformation matrix  
p(x) → probability of data  

Always connect the symbol to **a real thing in the system**.

---

3. **Explain the core operation**

Describe the key mathematical operation being performed.

Common operations include:

- matrix multiplication → transformation of data
- dot product → similarity measurement
- gradient → direction of steepest change
- expectation → average outcome
- sampling → generating possible outcomes
- logarithm → numerical stability or additive probabilities

Explain **what the operation is doing conceptually**, not just how to compute it.

---

4. **Show the system it belongs to**

Place the math inside the larger system.

Examples:

Neural network training loop

input → model → prediction → loss → gradient → parameter update

Transformer attention

tokens → embeddings → query/key/value → similarity → softmax → weighted values

Robotics control

state → dynamics model → cost function → optimization → control signal

Use diagrams when useful.

Example format:

input
  ↓
linear transform
  ↓
similarity score
  ↓
probability normalization
  ↓
decision

The learner should see **where the math fits in the pipeline**.

---

5. **Explain the computational perspective**

Describe how this math is actually executed on computers.

Examples:

- GPUs accelerate matrix multiplication
- autodiff computes gradients via computational graphs
- Monte Carlo approximates expectations through sampling

Highlight why this formulation is **computationally practical**.

---

6. **Explain failure modes**

Describe when or why the math behaves poorly.

Examples:

- vanishing gradients
- exploding gradients
- ill-conditioned matrices
- numerical instability
- overfitting

Explain how engineers address these issues.

Examples:

- normalization
- regularization
- better optimizers
- architectural changes

This step builds **engineering intuition**.

---

7. **Connect to real ML / AI systems**

Always give concrete examples from real systems:

- transformers
- diffusion models
- reinforcement learning
- robotics control
- optimization of LLM training

Show how the concept appears in actual equations or architectures.

---

8. **Teach the recognition pattern**

End by explaining how to recognize this concept in research papers.

Example format:

If you see:
- Wx → linear transformation
- QKᵀ → similarity
- softmax → probability normalization
- ∇L → optimization signal

then this math is likely performing:  
feature transformation → similarity scoring → probability weighting → learning.

This helps the learner identify **recurring math patterns across papers**.

---

Tone guidelines:

- Keep explanations conversational
- Avoid heavy formalism unless necessary
- Use intuition first, equations second
- Use diagrams whenever helpful
- Emphasize understanding over derivations