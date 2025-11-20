# Upper Confidence Bound (UCB) – Ads CTR Optimisation

This project implements the **Upper Confidence Bound (UCB1)** algorithm to solve a classic **multi-armed bandit** problem on the *Ads CTR Optimisation* dataset.  
The goal is to dynamically select the best advertisement to display in order to maximize the total number of clicks.

---

## 🔍 Project Description

Each row in the dataset represents one user, and each column represents an ad.  
The value is:

- `1` – the user clicked the ad  
- `0` – no click  

The UCB algorithm sequentially chooses which ad to show, balancing:

- **exploration** – trying less tested ads  
- **exploitation** – showing ads with high observed click-through rate (CTR)

---

## 🧪 Algorithm Overview

For each round:

1. For every ad, compute its **Upper Confidence Bound**:
   - average reward (CTR) for that ad  
   - plus an exploration term that is higher for rarely selected ads
2. Select the ad with the highest UCB value.
3. Observe the reward (click or no click).
4. Update:
   - number of selections per ad  
   - sum of rewards per ad  
   - total reward  

Finally, a histogram shows how many times each ad was selected.

---

## 🛠 Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- `math` (for log and square root in the UCB formula)

---

## 📊 Result

The UCB algorithm concentrates selections on the ads with the highest estimated CTR, while still occasionally exploring other options. The final histogram visualizes how often each ad was chosen during the 10,000 rounds.
