# Sequential Data & RNNs (Python / PyTorch)

**Sequential data** is data where the **order of elements carries meaning**. Unlike sets or tabular records where rows can be shuffled without changing the semantics, changing the index or timestamp in a sequence alters the information.

---

## 1. Two Main Perspectives

| Domain | What "Sequential" Means | Typical Examples |
| :--- | :--- | :--- |
| **Data Structures & Algorithms (DSA)** | Elements are stored or traversed in a linear order (contiguous memory or linked pointers). | Arrays, Linked Lists, Stacks, Queues, Deques |
| **Machine Learning & Systems** | Observations arrive or depend on prior steps over time or position. | Time series, text/tokens, audio, sensor streams, video frames |

---

## 2. Sequential Data in RNNs

In **Recurrent Neural Networks (RNNs)**, sequential data is modeled as an ordered series of steps $x_1, x_2, \dots, x_T$, where a hidden state $h_t$ carries context forward:

$$h_t = f\left(W_{hh} h_{t-1} + W_{xh} x_t + b_h\right)$$

Unlike tabular inputs, every sample in a batch typically has shape `(batch_size, seq_len, features)` (or `(seq_len, batch_size, features)` when `batch_first=False`).

---

## 3. Core Python Tensor Shapes & Conventions

* **Standard PyTorch layout:** `batch_first=True` $\rightarrow$ `(B, T, F)`
  * `B`: batch size
  * `T`: sequence length (number of time steps / tokens)
  * `F`: input feature dimension per step
* **Variable-length sequences:** Pad to the longest `T` in the batch, then use `pack_padded_sequence` / `pad_packed_sequence` so padding tokens do not corrupt hidden states or loss.
* **Causal masking (autoregressive tasks):** Prevent step $t$ from attending to future steps $> t$.

---

## 4. PyTorch Reference (GRU Sequence Encoder)

```python
import torch
import torch.nn as nn


class SeqEncoder(nn.Module):
    def __init__(self, input_dim: int, hidden_dim: int, num_layers: int = 1, dropout: float = 0.0):
        super().__init__()
        eff_dropout = dropout if num_layers > 1 else 0.0
        self.rnn = nn.GRU(
            input_size=input_dim,
            hidden_size=hidden_dim,
            num_layers=num_layers,
            batch_first=True,
            dropout=eff_dropout,
        )
        self.head = nn.Linear(hidden_dim, 1)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # x: (B, T, F)
        out, h_n = self.rnn(x)        # out: (B, T, H), h_n: (num_layers, B, H)
        last_hidden = h_n[-1]         # (B, H)
        return self.head(last_hidden) # (B, 1)


if __name__ == "__main__":
    torch.manual_seed(42)
    x = torch.randn(8, 20, 4) # batch=8, seq_len=20, features=4
    model = SeqEncoder(input_dim=4, hidden_dim=32, num_layers=2, dropout=0.2)
    logits = model(x)
    print(logits.shape) # torch.Size([8, 1])
```

---

## 5. Vanilla RNN vs. LSTM vs. GRU

| Aspect | Vanilla RNN | LSTM | GRU |
| :--- | :--- | :--- | :--- |
| **State** | Single hidden state $h_t$ | Cell state $c_t$ + hidden state $h_t$ | Single hidden state $h_t$ |
| **Long-range gradients** | Prone to vanishing/exploding | Gated additive path helps | Gated additive path helps |
| **Parameters** | Lowest | Highest (4 gates) | Moderate (3 gates) |
| **Best fit** | Short toys / concept demos | Long dependencies, nuanced memory | Strong default when compute is tight |

---

## 6. Common Algorithmic Patterns on Sequences

1. **Two Pointers:** Palindromes, sorted pair sums, in-place partitioning.
2. **Sliding Window:** Fixed/variable-size subarray sums, longest substring without repeats.
3. **Prefix Sums:** Range-sum queries in `O(1)` after `O(n)` preprocessing.
4. **Monotonic Stack/Queue:** Next greater element, stock span, histogram areas.

---

## 7. Practical Training & Debugging Checklist

* **Gradient clipping:** Use `torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)` to tame exploding gradients during BPTT.
* **Windowing / Leakage:** Never use random train/test splits on time series. Build sliding windows *after* splitting train/val/test chronologically (or use `TimeSeriesSplit`) so overlapping windows never leak across folds.
* **Normalization:** Fit scalers (`StandardScaler`, log/diff transforms) strictly on the training split; watch for look-ahead bias in rolling features.
* **Truncation / BPTT length:** Very long `T` slows training and raises memory pressure—compare truncated BPTT, strided windows, or 1D CNN/Transformer encoders.