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

## Mission 02 - Invent an Alphabet

### Checkpoint Evidence

- Vocabulary size: 65
- Encoding and decoding: Successful
- Input shape: torch.Size([32, 64])
- Target shape: torch.Size([32, 64])
- Target shift verification: Passed
- Result: Mission 2 passed.

### Experiment

I changed BLOCK_SIZE from 8 to 64 while keeping
BATCH_SIZE at 32.

I expected the larger block size to provide more
context without changing the vocabulary.

### Actual Results


**Block size: 8**

- Shape: torch.Size([32, 8])
- Vocabulary size: 65

Input: `'s his lo'`

Target: `' his lov'`


**Block size: 64**

- Shape: torch.Size([32, 64])
- Vocabulary size: 65

Input: `'Paris!\nWhat said my man, when my betossed soul\nDid not attend hi'`

Target: `'aris!\nWhat said my man, when my betossed soul\nDid not attend him'`


### Interpretation

The block size of 8 produced short fragments,
while the block size of 64 contained longer
sequences with multiple words and line breaks.

The vocabulary remained at 65 characters in both
experiments. Increasing the context length changes
how much information is available to the model,
not the number of unique characters.

### Comprehension Questions

1. Why use character tokens instead of words
or subwords?

Character tokenization is simpler to implement
and requires a smaller vocabulary, making it
appropriate for learning how language models work.

2. What does it mean if encode and decode
change the phrase?

It means the tokenizer is not correctly preserving
the original information. Encoding and decoding
should reconstruct the original text exactly.

3. What do BLOCK_SIZE and BATCH_SIZE control?

BLOCK_SIZE controls the sequence length and
maximum available context. BATCH_SIZE controls
how many sequences are processed together.

## Mission 03 - Make It Speak Badly

### Checkpoint Evidence

- Logits shape: torch.Size([32, 64, 65])
- Trainable parameters: 4225
- Initial loss: 4.6982
- Loss after 20 steps: 4.4906
- Loss after 500 steps: 2.5338
- Text generation: Successful
- Result: Mission 03 passed.

### Experiment

I trained two bigram models for 20 and 500 steps
using identical initial weights, learning rates,
starting tokens, and random seeds.

I expected longer training to produce more
recognizable character combinations and lower loss.

### Actual Results

Before training:


J
3u :Y3RJtbzDP'VFTwPGt'uY3UWdXR3LnqTCU,XptxcGY,uOhjZPImXEP-MAS-xKpGpOwisCbMI;IT3sDqrgZPptbAstPJ.WGIcTia3ZeKeTJ
zRN$PJ&XHmKbgEmFi'jhps
MvoiaxjYp.cNxF&X,lZHaFFghs3Lxxm:cTa;j-Hy.SejN NxieTw-vT'wuOEEhjce

After 20 steps:


J
3u :Y3RJtbzDP'VFTwPGt'uYRmWdXR3LnqTCU,XptxcGY,uOhjZPImXEP-MAS-xKpGpOwisCbMI;IT3sDqrgZPptbAstPJ.WGIcTia3ZeKedJ
zRN$PJ&XHmKbgEmFi'jhps
MvoiaxjYpapDHcYu,lZHaFFghs3Lxxm:cTanj-Hy.Seju dFieTw-vT'wuOEEhjce

After 500 steps:


I
O: asaRE:
NDUp, te othut mWdXFarnd he, preckn,
OLenthif o--wishelapiwisers we buroreanotsthelu.Whacody inde evyR:
PEdVImangENofowhas
SThind.
UCENGr url hathapr me machan fHe.
BUN d iere--d'durore ce

### Interpretation

The untrained model generated random letters,
numbers, and punctuation.

After 20 steps, the output remained mostly random.

After 500 steps, the model produced more natural
spacing and recognizable words such as he, we,
hath, and me.

The training loss decreased by approximately 46.1
percent, demonstrating that the model learned
statistical relationships between characters.

The output remained incoherent because the bigram
model only uses the current character to predict
the next character.

### Comprehension Questions

1. Why build a bigram model first?

It provides a simple baseline for understanding
prediction, loss, optimization, and generation
before introducing more complex architectures.

2. What are logits?

Logits are raw, unnormalized prediction scores.
Softmax converts these scores into probabilities.

3. What are the five important actions in the
training loop?

- Obtain a batch of training data.
- Perform a forward pass and calculate loss.
- Clear existing gradients.
- Perform backpropagation.
- Update weights using the optimizer.
