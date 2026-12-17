*This README provides an AI Generated summary of folders*

# Math Concepts

A personal collection of small math experiments, written by hand to learn how they work.

Each concept has its own folder with a Jupyter notebook that explains the idea and runs the code.

## Concepts

| Folder | Concept | What it explores |
| --- | --- | --- |
| [Attenuation Function](Attenuation%20Function/) | $f(x) = x^n$ | How raising a value between 0 and 1 to a growing exponent makes it shrink progressively, and how the exponent controls how sharp that change is. |
| [Softmax](Softmax/) | $P_i = \frac{e^{z_i}}{\sum_j e^{z_j}}$ | How a vector of raw scores, negative or on any scale, turns into probabilities between 0 and 1 that add up to 1, and how temperature makes that distribution sharper or flatter. |
| [Exponential Moving Average](Exponential%20Moving%20Average/) | $EMA_t = \alpha X_t + (1-\alpha)EMA_{t-1}$ | How to smooth a noisy sequence of numbers so trends are easier to see, and how the smoothing factor $\alpha$ controls how closely the average follows the raw data. |
| [Derivatives](Derivatives/) | $f'(x) = \lim_{h\to 0} \frac{f(x+h) - f(x)}{h}$ | How fast a function's output changes as its input changes, computed numerically with a tiny step $h$, plus the shortcut rules for finding derivatives by hand. |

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

#### Temperature

Temperature `T` divides each score before the exponential. A low `T` widens the gaps between scores, so the largest value takes almost all the probability. A high `T` shrinks the gaps, so the probabilities move closer together. At `T = 1` it is plain softmax.

$$
P_i = \frac{e^{z_i / T}}{\displaystyle\sum_{j=1}^n e^{z_j / T}}
$$

The same example vector at different temperatures:

| T | Result |
| --- | --- |
| 0.5 | `[1.4e-07, 1.0, 0.0038]` |
| 1 | `[0.00035, 0.94, 0.058]` |
| 2 | `[0.015, 0.79, 0.2]` |
| 4 | `[0.085, 0.61, 0.3]` |

- [`softmax.ipynb`](Softmax/softmax.ipynb): explanation, formulas and code for softmax and temperature

### Exponential Moving Average

Each new point of the average mixes a share $\alpha$ of the current value with a share $1-\alpha$ of the previous average, so older values fade out step by step. This dampens short-term spikes and dips. It doesn't remove outliers, though: a sudden huge or zero reading still pulls the average, just less.

$$
EMA_t = \alpha X_t + (1-\alpha)EMA_{t-1}
$$

The notebook smooths a short noisy series with $\alpha = 0.3$. The blue line is the raw data and the orange line is the EMA.

- [`ema.ipynb`](Exponential%20Moving%20Average/ema.ipynb): explanation, formula and code
- [`ema_plot.png`](Exponential%20Moving%20Average/ema_plot.png): the generated chart

![Raw data and its exponential moving average with alpha 0.3](Exponential%20Moving%20Average/ema_plot.png)

### Derivatives

A derivative is the slope of a function at a single point. Take the slope between a point $x$ and a second point a small step $h$ further along, then shrink $h$ toward 0. What's left is the instantaneous rate of change.

$$
f'(x) = \lim_{h\to 0} \frac{f(x+h) - f(x)}{h}
$$

The notebook works through two examples:

1. $f(x) = x^2$, whose derivative $f'(x) = 2x$ comes straight from the power rule.
2. $f(x) = \frac{x^3 + e}{\alpha}$ with $\alpha = 0.4$, whose derivative is approximated in code with the limit formula and $h = 0.0001$.

It then goes through the shortcut rules, each with worked examples:

| Rule | Formula | Example |
| --- | --- | --- |
| Identity | $(x)' = 1$ | $x \Rightarrow 1$ |
| Power | $(x^n)' = n x^{n-1}$ | $x^3 \Rightarrow 3x^2$ |
| Constant | $(c)' = 0$ | $x^3 + 3 \Rightarrow 3x^2$ |
| Sum | $(f + g)' = f' + g'$ | $x^2 + x \Rightarrow 2x + 1$ |
| Difference | $(f - g)' = f' - g'$ | $x^2 - x \Rightarrow 2x - 1$ |
| Constant multiple | $(c \cdot f)' = c \cdot f'$ | $3x^2 \Rightarrow 6x$ |
| Product | $(f \cdot g)' = f'g + fg'$ | $x^3 \cdot x^2 \Rightarrow 3x^4 + 2x^4 = 5x^4$ |
| Quotient | $\left(\frac{f}{g}\right)' = \frac{f'g - fg'}{g^2}$ | $\frac{x^2}{x+1} \Rightarrow \frac{x^2 + 2x}{(x+1)^2}$ |
| Chain | $f(g(x))' = f'(g(x)) \cdot g'(x)$ | $(x^2 + 1)^3 \Rightarrow 6x(x^2 + 1)^2$ |

- [`derivatives.ipynb`](Derivatives/derivatives.ipynb): explanation, examples and rules
- [`function_and_derivative.png`](Derivatives/function_and_derivative.png): the generated chart for the second example

![The function (x³ + e) / 0.4 and its derivative](Derivatives/function_and_derivative.png)
