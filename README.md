# learning-ai

Four small programs that teach a single artificial neuron to sort numbers into two groups.

**Status:** finished with. All four ran when I tidied this up in December 2026.

## What it does

Each program has a short list of examples built in, with the right answer for each one. It goes through them again and again, adjusting its weights until it gets them right, then prints the weights.

| Program | What it tries |
|---|---|
| Example 1 | Two inputs. Only changes the weights after a wrong answer. |
| Example 2 | The same, but changes them after a right answer too. It doesn't find an answer. |
| Example 3 | Example 1 with three inputs. |
| Example 4 | Example 1 with a different method, called Adaline, which looks at how wrong each answer was. |

## How it's built

Python, with no extra libraries.

## How to run it

```
python "ANN Example 1 - 2 Predictor Negative Reinforcement.py"
```

| Program | What it should print |
|---|---|
| Example 1 | -28, 1 and 6.7 |
| Example 4 | Roughly -2.2, 0.22 and 0.37, a little different each time |

## Notes to self

- In Example 4, `ro` sets how big each step is. Change it, or the range of the starting weights, to see what happens.
- The title of Example 4 says LSME, but it should be LMSE (least mean square error).
