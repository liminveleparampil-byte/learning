# Introduction to Machine Learning (ML)

What is Machine Learning, how does it differ from traditional programming, and what are the main types of ML algorithms?

---

## 1. Traditional Programming vs. Machine Learning

In traditional computer programming, humans write explicit step-by-step rules in code:

```
[ Traditional Code ] : Input Data  +  Human Written Rules  --->  Output Results
```

In **Machine Learning**, instead of humans writing rules, we feed large amounts of data and correct answers into an algorithm, and **the computer learns the rules by itself**:

```
[ Machine Learning ]: Input Data  +  Correct Answers (Labels)  --->  Computer Learns Rules (Model)
```

### Example: Spam Email Filter
- **Traditional Approach**: Write hundreds of `if/else` checks looking for words like "buy now" or "free money". Spammers easily bypass this by spelling words as "F.r.e.e".
- **Machine Learning Approach**: Feed 10,000 spam emails and 10,000 normal emails into an ML algorithm. The algorithm automatically detects thousands of subtle statistical patterns that distinguish spam from real email.

---

## 2. The 3 Main Types of Machine Learning

Machine Learning is divided into **three core paradigms**:

```
                              [ Machine Learning ]
                                 /      |      \
                                /       |       \
           [ Supervised Learning ]  [ Unsupervised ]  [ Reinforcement ]
```

### 1. Supervised Learning (Learning with a Teacher)
The algorithm is trained on **labeled data** (input data paired with the correct answers).
- **Goal**: Learn a formula that maps input $X$ to target output $Y$.
- **Examples**:
  - **Classification**: Is this email Spam or Not Spam? Is this image a Cat or a Dog?
  - **Regression**: Predicting house prices based on size, location, and bedrooms.

### 2. Unsupervised Learning (Finding Hidden Patterns)
The algorithm is given **unlabeled data** (no correct answers provided).
- **Goal**: Discover hidden groupings, clusters, or patterns within the data on its own.
- **Examples**:
  - **Customer Clustering**: E-commerce stores grouping customers by purchasing habits without human intervention.
  - **Anomaly Detection**: Detecting credit card fraud by spotting unusual spending spikes.

### 3. Reinforcement Learning (Learning by Trial & Error)
An AI **Agent** learns how to interact with an **Environment** to maximize a **Reward**.
- **Goal**: Perform actions, receive positive rewards for good decisions and negative penalties for mistakes, and learn the optimal strategy.
- **Examples**:
  - **Self-Driving Cars**: Learning to steer, accelerate, and avoid obstacles.
  - **Game Playing AI**: AlphaGo beating world champions at Go and Chess.

---

## 3. The 5-Step Machine Learning Pipeline

Every real-world ML project follows a 5-step lifecycle:

```
[ 1. Data Collection ] ---> [ 2. Data Cleaning ] ---> [ 3. Model Training ] ---> [ 4. Evaluation ] ---> [ 5. Deployment ]
```

1. **Data Collection**: Gathering thousands of raw data samples (images, sensor readings, logs).
2. **Data Cleaning & Preprocessing**: Removing corrupted data, scaling numbers, and extracting useful features.
3. **Model Training**: Feeding data into the algorithm so it can adjust its internal parameters (weights).
4. **Evaluation**: Testing the model on brand-new unseen data to measure accuracy.
5. **Deployment**: Exporting the trained model to run on servers, web apps, smartphones, or Embedded Microcontrollers (TinyML).
