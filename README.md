*This README provides an AI Generated summary of folders*

# Math Concepts

A personal collection of small math experiments, written by hand to learn how they work.

Each concept has its own folder with a Jupyter notebook that explains the idea and runs the code.

## Concepts

| Folder | Concept | What it explores |
| --- | --- | --- |
| [Attenuation Function](Attenuation%20Function/) | $f(x) = x^n$ | How raising a value between 0 and 1 to a growing exponent makes it shrink progressively, and how the exponent controls how sharp that change is. |
| [Softmax](Softmax/) | $P_i = \frac{e^{z_i}}{\sum_j e^{z_j}}$ | How a vector of raw scores, negative or on any scale, turns into probabilities between 0 and 1 that add up to 1. |

<!-- Add a new row above for each new concept folder. -->

### Attenuation Function

Values between `0` and `1` are raised to the exponents `1` through `7`, with one curve per starting value. Values close to `1` fade slowly and values close to `0` collapse almost right away, while `0` and `1` stay flat.

- [`attenuation_function.ipynb`](Attenuation%20Function/attenuation_function.ipynb): explanation and code
- [`plot.png`](Attenuation%20Function/plot.png): the generated chart

![Attenuation curves for exponents 1 to 7](Attenuation%20Function/plot.png)

### Softmax

Each value is passed through $e^{z}$, which makes it positive, and then divided by the sum of all those exponentials, so the results add up to 1. Larger inputs get a much larger share, which is why softmax is used to turn a neural network's output scores into probabilities.

$$
P_i = \frac{e^{z_i}}{\displaystyle\sum_{j=1}^n e^{z_j}}
$$

The notebook runs it on an example vector:

```
[-4.78, 3.12, 0.34]  →  softmax  →  [0.00035, 0.94, 0.058]
```

- [`softmax.ipynb`](Softmax/softmax.ipynb): explanation, formula and code
