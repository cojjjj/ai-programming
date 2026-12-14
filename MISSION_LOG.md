# LLM Final Project - Mission Log

## Mission 01 - Find the Signal

### Checkpoint Evidence

- Total characters: 1115394
- Training characters: 1003854
- Validation characters: 111540
- Result: Mission 1 passed.

### Experiment

I examined 120 characters from three different
positions in the Tiny Shakespeare dataset.

I expected to find recurring formatting patterns
and similarities in the writing style.

**Sample at 0%:**

```text
First Citizen:
Before we proceed any further, hear me speak.

All:
Speak, speak.

First Citizen:
You are all resolved ra
```

**Sample at 50%:**

```text
 flattering truth of sleep,
My dreams presage some joyful news at hand:
My bosom's lord sits lightly in his throne;
And 
```

**Sample at 90%:**

```text
?

GREMIO:
Good morrow, neighbour Baptista.

BAPTISTA:
Good morrow, neighbour Gremio.
God save you, gentlemen!

PETRUCHI
```

### Observations

The first sample contained speaker names, colons,
repeated words, and blank lines between speakers.
The second sample contained poetic dialogue,
apostrophes, commas, and line breaks.
The third sample contained uppercase speaker names
and repeated greetings.

These results demonstrate that the model can learn
formatting patterns in addition to spelling and
character sequences.

### Comprehension Questions

1. What is the model's training objective?

The objective is to predict the next character
while minimizing prediction loss.

2. Which split changes the weights?

The training split updates the model's weights
through backpropagation and optimization.

3. Why keep validation separate?

Validation measures how well the model generalizes
to unseen data instead of memorizing training data.
