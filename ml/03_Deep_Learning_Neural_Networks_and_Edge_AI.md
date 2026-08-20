# Deep Dive: The 3 Types of ML & What Comes Next (Neural Networks & Edge AI)

---

## 1. Deep Dive into the 3 Types of Machine Learning

```
                              [ Machine Learning ]
                                 /      |      \
                                /       |       \
           [ Supervised Learning ]  [ Unsupervised ]  [ Reinforcement ]
```

### 1. Supervised Learning (Learning with Flashcards / Teacher)
In Supervised Learning, you provide the computer with **Inputs ($X$)** AND the **Correct Target Answers ($Y$)**. It's like studying with a set of flashcards.

Supervised Learning is split into **two main tasks**:

| Task | What It Predicts | Real-World Example |
| :--- | :--- | :--- |
| **Classification** | A discrete **Category or Label** | "Is this email **Spam** or **Not Spam**?" / "Is this tumor **Malignant** or **Benign**?" |
| **Regression** | A continuous **Number** | "What will this house sell for? (**\$450,000**)" / "What will tomorrow's temp be? (**28°C**)" |

---

### 2. Unsupervised Learning (The Detective / Self-Sorting Mode)
In Unsupervised Learning, you provide the computer with raw data ($X$), but **NO correct answers or labels ($Y$)**.

The computer acts like a detective looking for hidden patterns:

1. **Clustering**: Grouping similar data points together.
   - *Example*: An e-commerce site analyzes 100,000 customer purchase histories and automatically groups them into 3 clusters: *"Bargain Hunters"*, *"Tech Enthusiasts"*, and *"Weekend Shoppers"*.
2. **Anomaly Detection**: Spotting weird data points that don't belong.
   - *Example*: A bank monitoring credit card swipes detects an unusual \$5,000 transaction in another country and flags it as potential fraud.

---

### 3. Reinforcement Learning (Puppy Training / Video Games)
In Reinforcement Learning, there are **no datasets**! Instead, an **AI Agent** interacts with an **Environment** and learns through **Trial & Error**:

```
[ AI Agent (Robot / Car) ] ---> Performs Action ---> [ Environment ]
            ^                                             |
            |                                             v
            +----- Receives Reward (+10) or Penalty (-50) -+
```

- **Good Action** (Robot steps forward safely) $\to$ Give **+10 Reward 🦴**
- **Bad Action** (Robot crashes into wall) $\to$ Give **-50 Penalty ⚡**

Over millions of simulated attempts, the agent learns the ultimate policy to maximize its score (e.g. self-driving cars, drone balancing, or beating world champions at Chess and Go).

---

## 2. What Comes NEXT? Deep Learning & Artificial Neural Networks

Simple Machine Learning formulas like $y = wx + b$ work great for clean spreadsheets. But what happens when you try to recognize a human face in a 4K camera video or understand spoken human speech?

Spreadsheet ML fails because real-world data is extremely complex! That's where **Deep Learning** comes in.

### 1. What Is an Artificial Neuron (Perceptron)?
Deep Learning is inspired by the human brain. The fundamental building block is an **Artificial Neuron**:

```
Input 1 (x₁) --(Weight w₁)--> \
Input 2 (x₂) --(Weight w₂)----> [ SUM: ∑ (w·x) + b ] ---> [ Activation (ReLU) ] ---> Output
Input 3 (x₃) --(Weight w₃)--> /
```

1. **Inputs ($x$)**: Incoming signals (e.g. pixel brightness values).
2. **Weights ($w$)**: Strengths of each input connection.
3. **Summation**: Multiplies inputs by weights and adds a bias ($b$).
4. **Activation Function (ReLU / Sigmoid)**: A non-linear switch that decides whether the neuron should "fire" or stay silent!

---

### 2. Deep Neural Networks (Multiple Layers)
By connecting thousands of artificial neurons into **Layers**, a Deep Neural Network breaks complex problems down into simple hierarchy steps:

```
[ Input Layer ] -------> [ Hidden Layer 1 ] -------> [ Hidden Layer 2 ] -------> [ Output Layer ]
(Raw Pixels)            (Detects Edges)             (Detects Eyes/Nose)          ("It's a Dog!")
```

- **Layer 1 (Edges)**: Detects simple dark/light straight lines.
- **Layer 2 (Shapes)**: Combines lines to detect circles, corners, and textures.
- **Layer 3 (Features)**: Combines shapes to recognize eyes, noses, and ears.
- **Output Layer**: Outputs final decision probabilities (*98% Dog, 2% Cat*).

---

## 3. Machine Learning on Embedded Devices (Edge AI / TinyML)

Traditionally, deep neural networks ran on massive power-hungry GPU cloud servers. 

Today, **Edge AI / TinyML** allows trained neural networks to run directly on local microcontrollers, camera SoCs, and Linux boards (like NXP, Raspberry Pi, Jetson, and ASPEED BMC chips)!

### How Edge AI Works:
1. **Model Quantization**: Converts 32-bit floating-point math numbers down to 8-bit integers (`int8`), making the neural network **4x smaller** and **10x faster**!
2. **Local Execution**: Runs locally on hardware NPUs (Neural Processing Units) without needing an internet connection.
3. **Use Cases**:
   - Real-time face detection on battery-powered smart doorbells.
   - Predictive maintenance on industrial motors via vibration sensors.
   - Thermal anomaly detection on server BMC chips.
