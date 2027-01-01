# Recurrent Neural Network (RNN) Architecture

## 1. Core Concept
A **Recurrent Neural Network (RNN)** is a neural network designed for sequential data (time series, text, speech). Unlike standard feedforward networks, an RNN maintains a **hidden state (\(h_t\))** that acts as a memory buffer, passing information from previous time steps (t-1) to the current step (t).

* **Parameter Sharing:** The exact same weight matrices are reused at every time step, allowing the model to handle variable-length sequences efficiently.
* **Unfolding in Time:** A cyclic RNN cell can be unrolled across time steps \(t = 1, 2, \dots, T\) into a chain of identical layers.

---

## 2. Mathematical Formulation

At each time step t, the network takes the current input vector \(x_t\) and the previous hidden state \(h_{t-1}\) (typically initialized as \(h_0 = \mathbf{0}\)):

### Hidden State Update
\[h_t = \tanh(W_{xh} x_t + W_{hh} h_{t-1} + b_h)\]

### Output Calculation
\[\hat{y}_t = \text{softmax}(W_{hy} h_t + b_y) \quad \text{(or linear/sigmoid depending on task)}\]

| Symbol | Dimension | Description |
| :--- | :--- | :--- |
| \(x_t\) | \(\mathbb{R}^{d}\) | Input vector at time step t |
| \(h_t\) | \(\mathbb{R}^{h}\) | Hidden state vector at time step t |
| \(W_{xh}\) | \(\mathbb{R}^{h \times d}\) | Input-to-hidden weight matrix |
| \(W_{hh}\) | \(\mathbb{R}^{h \times h}\) | Hidden-to-hidden (recurrent) weight matrix |
| \(W_{hy}\) | \(\mathbb{R}^{o \times h}\) | Hidden-to-output weight matrix |
| \(b_h, b_y\) | \(\mathbb{R}^h, \mathbb{R}^o\) | Bias vectors |

---

## 3. Architectural Patterns (Input → Output)

| Type | Structure | Use Case |
| :--- | :--- | :--- |
| **One-to-One** | x → y | Standard classification (non-sequential) |
| **One-to-Many** | \(x \rightarrow (y_1, y_2, \dots, y_T)\) | Image captioning, music generation |
| **Many-to-One** | \((x_1, x_2, \dots, x_T) \rightarrow y\) | Sentiment analysis, sequence classification |
| **Many-to-Many (Synced)** | \((x_1, \dots, x_T) \rightarrow (y_1, \dots, y_T)\) | Video frame labeling, POS tagging |
| **Many-to-Many (Encoder-Decoder)** | \((x_1, \dots, x_T) \rightarrow (y_1, \dots, y_{T'})\) | Machine translation, text summarization |

---

## 4. Training & Key Challenges

* **Backpropagation Through Time (BPTT):** Gradients are calculated by unrolling the network and applying the chain rule backward from t = T down to t = 1.
* **Vanishing Gradients:** Repeated multiplication of the Jacobian matrix (and \(\tanh'\) derivatives < 1) causes gradients to shrink exponentially over long sequences, preventing the model from learning long-term dependencies.
* **Exploding Gradients:** When eigenvalues of \(W_{hh}\) are > 1, gradients grow exponentially, destabilizing training.
  * *Fix:* **Gradient Clipping** (capping the norm of gradients).

---

## 5. Major RNN Variants

* **LSTM (Long Short-Term Memory):** Introduces a separate **Cell State (\(C_t\))** as a long-term memory highway regulated by three gates: **Forget**, **Input**, and **Output** gates.
* **GRU (Gated Recurrent Unit):** A streamlined variant combining the hidden and cell states, using only two gates: **Reset** and **Update** gates.
* **Bidirectional RNN (Bi-RNN):** Runs two parallel RNNs—one forward (1 → T) and one backward (T → 1)—concatenating their hidden states so predictions incorporate both past and future context.
* **Stacked (Deep) RNN:** Stacks multiple recurrent layers vertically so higher layers capture more abstract temporal representations.

---

## 6. Minimal PyTorch Example

```python
import torch
import torch.nn as nn

class SimpleRNN(nn.Module):
    def __init__(self, input_size: int, hidden_size: int, output_size: int):
        super().__init__()
        self.rnn = nn.RNN(input_size, hidden_size, batch_first=True)
        self.fc = nn.Linear(hidden_size, output_size)

    def forward(self, x):
        # x shape: (batch_size, seq_len, input_size)
        out, h_n = self.rnn(x)
        # Many-to-One: use the final time step's hidden state
        logits = self.fc(out[:, -1, :])
        return logits

model = SimpleRNN(input_size=10, hidden_size=32, output_size=2)
sample_input = torch.randn(4, 15, 10)  # batch=4, seq_len=15, features=10
output = model(sample_input)           # shape: (4, 2)
```
