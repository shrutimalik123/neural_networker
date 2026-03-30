# 🧠 The Neural Networker - Weighted Logic Sim

A mathematical puzzle game inspired by the architecture of Artificial Intelligence. You play as a System Architect calibrating a synthetic neuron. Your mission is to take a weak base signal and amplify it using various "Dendrites" (weighted multipliers) to hit a precise target threshold. Undershoot, and the signal fades; overshoot, and the system suffers a neural overload.

This project focuses on teaching:
* **Multiplicative Accumulation:** Using the `*=` operator to simulate exponential signal growth.
* **Floating Point Precision:** Formatting decimal outputs using `:.2f` for professional UI display.
* **Threshold Logic:** Implementing "Activation Functions" that determine success based on specific numeric ranges.
* **State Management:** Tracking which pathways are active to prevent redundant logic calculations.

---

## ✨ Features

* **Exponential Scaling:** Unlike additive games, selecting a multiplier of `x3.0` can drastically change the game state in one move.
* **Dynamic Targets:** Every session generates a new Base Signal and a new Target Threshold, requiring unique strategy every time.
* **Precision Scoring:** Success isn't just about reaching the goal; it's about staying within a specific "+5" safety buffer.
* **Input Normalization:** Automatically handles various text cases (e.g., "alpha", "Alpha", "ALPHA").

---

## 🚀 How to Run the Game

### 1. Prerequisites
You need **Python 3** installed.

### 2. Setup and Execution
1.  **Save the Code:** Save the script as `neural_networker.py`.
2.  **Open Terminal:** Navigate to the folder containing the file.
3.  **Run the Script:**
    ```bash
    python neural_networker.py
    ```

### 3. Gameplay Instructions
1.  **Check the Threshold:** Look at the Target Output (e.g., 45.00).
2.  **Select Dendrites:** Choose a pathway like **Beta (x2.0)** to multiply your current signal.
3.  **Calibrate:** Continue activating pathways until you are as close to the target as possible.
4.  **Fire the Signal:** Type **'Q'** to submit your final value and see if the neuron activates!



---

## 🧠 Code Structure Highlights

### Exponential Growth
In AI, weights are rarely added; they are almost always multiplied. This means the order in which you pick your dendrites doesn't change the final math, but it changes how fast you approach the "danger zone" of the threshold.

```python
# The signal grows exponentially based on the chosen weight
current_signal *= dendrites[choice]

