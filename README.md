*This README provides an AI Generated summary of folders*

# Math Concepts

A personal collection of small math experiments, written by hand to learn how they work.

Each concept has its own folder with a Jupyter notebook that explains the idea, runs the code, and plots the result.

## Concepts

| Folder | Concept | What it explores |
| --- | --- | --- |
| [Attenuation Function](Attenuation%20Function/) | `f(x) = xⁿ` | How raising a value between 0 and 1 to a growing exponent makes it shrink progressively, and how the exponent controls how sharp that change is. |

<!-- Add a new row above for each new concept folder. -->

### Attenuation Function

Values between `0` and `1` are raised to the exponents `1` through `7`, with one curve per starting value. Values close to `1` fade slowly and values close to `0` collapse almost right away, while `0` and `1` stay flat.

- [`discount_curve.ipynb`](Attenuation%20Function/discount_curve.ipynb): explanation and code
- [`plot.png`](Attenuation%20Function/plot.png): the generated chart

![Attenuation curves for exponents 1 to 7](Attenuation%20Function/plot.png)
