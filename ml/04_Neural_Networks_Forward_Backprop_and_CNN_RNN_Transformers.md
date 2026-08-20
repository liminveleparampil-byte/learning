# Neural Networks: Forward Pass, Backpropagation & Modern Architectures (CNN, RNN, Transformers)

How do neural networks pass data forward, correct millions of internal weights backward, and what are the major architectures powering modern AI?

---

## 1. How a Neural Network Computes: Forward Propagation

Forward Propagation is the process where input data flows forward through the network layers to produce a final prediction.

```
[ Input Vector X ] ---> [ Layer 1: Z₁ = W₁X + b₁ ] ---> [ Activation A₁ = ReLU(Z₁) ] 
                                                                 |
                                                                 v
[ Output Y_pred ] <--- [ Activation A₂ = Softmax(Z₂) ] <--- [ Layer 2: Z₂ = W₂A₁ + b₂ ]
```

### The 2 Equations of Every Neuron Layer:
For every layer $l$ in a neural network:
1. **Weighted Linear Sum ($Z$)**:
   $$Z = W \cdot X + b$$
2. **Non-Linear Activation ($A$)**:
   $$A = f(Z)$$

---

## 2. Why Do We Need Activation Functions?

Without activation functions, even a 100-layer deep neural network is mathematically equal to just **one simple flat linear equation** ($y = wx + b$).

Activation functions introduce **Non-Linearity**, allowing neural networks to learn complex curved shapes, faces, human speech, and language!

### The 3 Most Popular Activation Functions

| Activation Function | Math Formula | What It Does | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **ReLU (Rectified Linear Unit)** | $f(x) = \max(0, x)$ | Replaces negative numbers with `0`, keeps positive numbers unchanged. | Hidden layers in almost all modern networks. |
| **Sigmoid** | $f(x) = \frac{1}{1 + e^{-x}}$ | Squeezes any number into a value between `0.0` and `1.0`. | Binary classification (True/False outputs). |
| **Softmax** | $f(x_i) = \frac{e^{x_i}}{\sum e^{x_j}}$ | Converts a vector of numbers into a **Probability Distribution** summing to 100%. | Multi-class classification (Cat vs Dog vs Bird). |

---

## 3. How Neural Networks Learn: Backpropagation & Chain Rule

When a neural network makes a wrong prediction (e.g. predicts a Cat image is a Dog), how does it figure out which exact weights out of 1,000,000 weights were at fault?

The answer is **Backpropagation** (invented by Geoffrey Hinton & Rumelhart in 1986):

```
1. Forward Pass:  Data flows Left ---> Right (Generates Prediction & Measures Loss Error)
2. Backward Pass: Error flows Right ---> Left (Calculates Gradient Derivative for every Weight!)
```

### The Chain Rule of Calculus
Using the calculus **Chain Rule**, Backpropagation calculates the partial derivative $\frac{\partial \text{Loss}}{\partial W}$ layer-by-layer backwards from the output back to the input layer.

Every weight $W$ in the network is updated using Gradient Descent:

$$W_{\text{new}} = W_{\text{old}} - \left( \alpha \times \frac{\partial \text{Loss}}{\partial W} \right)$$

- $\alpha$ is the **Learning Rate**.

---

## 4. The 3 Major Neural Network Architectures

Different real-world tasks require specialized neural network designs:

```
                          [ Deep Neural Networks ]
                               /     |     \
                              /      |      \
                        [ CNN ]   [ RNN ]   [ Transformers ]
                       (Vision)   (Audio)    (Text / LLMs)
```

### 1. CNN (Convolutional Neural Network) — Built for Vision
- **How it works**: Uses small sliding 2D filter matrices (kernels) that scan over pixels to detect visual features (edges, corners, textures, eyes, wheels).
- **Use Cases**: Camera object detection, facial recognition, medical X-ray diagnosis, self-driving car vision.

### 2. RNN / LSTM (Recurrent Neural Network) — Built for Sequential Data
- **How it works**: Contains internal memory loops that pass information from previous time-steps forward.
- **Use Cases**: Speech recognition, time-series sensor telemetry, weather forecasting.

### 3. Transformers & Attention — Built for Language & LLMs
- **How it works**: Uses **Self-Attention** mechanisms to process entire sentences simultaneously, weighing the relationships between all words in parallel.
- **Use Cases**: Large Language Models (LLMs like ChatGPT, Gemini, Claude), real-time language translation, code generation.
