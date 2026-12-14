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

## Mission 04 - Give It a Memory

### Checkpoint Evidence

- Token IDs: torch.Size([32, 64])
- Token vectors: torch.Size([32, 64, 64])
- Context vectors: torch.Size([32, 64, 64])
- Logits: torch.Size([32, 64, 65])
- Initial loss: 4.1311
- Result: Mission 04 checkpoint passed.

### Experiment

I compared causal averaging with an identity
matrix using identical initial weights and
500 training steps for each model.

I expected access to previous characters to
potentially improve next-character prediction.

### Actual Results

Causal averaging initial loss: 4.1311
Causal averaging final loss: 3.0995

Identity matrix initial loss: 4.4321
Identity matrix final loss: 2.4777

Causal averaging generation:


IFO: aeafnte tn'
nTeg tdua mddhhaandoe ,ep:ecsn,uuhe t mogo- An 

lapvwisernIoI es,orgoep
sAwelu. tIc iyn,edede
yRdf lat m
n,E oio tps
b hthaumsan er url hategps mt m:chanreH hteenhdhiete-isbwu
orhice

Identity matrix generation:


Whit asafnte tid, te otheared tharnd he, preckn,

Henthim, achile lapiwisers we burorean,
TAneluprt, ody;
Idedeve d tlde mang yofowhes
brothangean t.

Fl hathapr me machand-He.
Fen d iere--sthurore ce

### Interpretation

The identity matrix unexpectedly achieved a
lower training loss than causal averaging.

Its generated output also contained more
recognizable words and character combinations.

Causal averaging assigns equal weight to
available previous positions, which can dilute
important information about the current token.

The identity matrix preserves information
about the current token without mixing it
with previous positions.

This demonstrates why learned attention is
important. A model should learn which positions
are relevant instead of weighting them equally.

Lower training loss alone does not establish
better generalization to unseen data.

### Comprehension Questions

1. Why is a token ID not enough?
Why do we need embeddings?

Token IDs are numerical identifiers that do
not inherently represent relationships between
characters. Embeddings provide trainable vector
representations that allow the model to learn
useful relationships between tokens.

2. Why is position information necessary?

Position information allows the model to
distinguish the order of tokens. For example,
dog bites man and man bites dog contain the
same words but communicate different meanings.

3. What does the lower-triangular matrix enforce?

It ensures that each position can access only
itself and previous positions. This prevents
the model from accessing future tokens when
predicting the next character.

## Mission 05 - Teach It What Matters

### Checkpoint Evidence

- Input shape: torch.Size([32, 64, 64])
- Output shape: torch.Size([32, 64, 32])
- Attention weights: torch.Size([32, 64, 64])
- Attention normalization: Passed
- Causal masking: Passed
- Result: Mission 05 checkpoint passed.

### Experiment

I compared self-attention with the causal mask
enabled and disabled using the same input
embeddings and attention head.

I expected removing the mask to allow positions
to access future tokens.

### Actual Results

- Masked future attention: 0.0000
- Unmasked future attention: 1031.0046
- Unmasked future attention percentage:
  50.34%

![Attention comparison](mission05_attention.png)

### Interpretation

With the causal mask enabled, the attention map
was lower triangular and future attention was zero.

Removing the mask allowed attention weights
above the diagonal, giving positions access
to future characters.

This creates data leakage because the model
could access characters it is supposed to predict.

A low training loss alone does not prove that
a language model is correctly implemented.

The attention map visualizes an internal weighting
operation, not the thoughts of the model.

This experiment tested attention behavior,
not the training loss of a trained attention model.

### Comprehension Questions

1. What are query, key, and value?

A query represents what information the current
position is looking for.

A key represents information used to determine
how relevant a position is to a query.

A value contains the information that is combined
using the calculated attention weights.

2. Why scale dot products by head_size ** -0.5?

Scaling prevents dot products from becoming
excessively large as the head dimension increases.
This helps prevent softmax saturation and
supports stable gradients during training.

3. Why apply the mask before softmax?

Applying the mask before softmax assigns negative
infinity to prohibited positions. Softmax then
converts those positions to zero probability
while normalizing the allowed positions.

## Mission 06 - Assemble the Transformer

### Checkpoint Evidence

- Device: CUDA
- Logits: torch.Size([32, 64, 65])
- Initial loss: 4.3108
- Parameters: 816,705
- Finite loss: Passed
- Result: Mission 06 checkpoint passed.

### Architecture

- Vocabulary size: 65
- Context window: 64
- Embedding dimensions: 128
- Attention heads: 4
- Transformer layers: 4
- Feed-forward dimensions: 512
- Dropout: 0.15
- Residual connections
- Layer normalization
- Causal self-attention

### Experiment

I compared Transformer models containing one,
two, and four layers without training them.

All other architectural settings remained
the same.

I expected parameter counts to increase as
additional Transformer blocks were added.

### Actual Results

- One layer: 223,041 parameters
- Two layers: 420,929 parameters
- Four layers: 816,705 parameters

Each additional Transformer block adds
197,888 parameters.

### Interpretation

The parameter count increased linearly with
the number of Transformer blocks.

Each additional block introduces its own
attention projections, feed-forward network,
and layer normalization parameters.

The token embeddings, positional embeddings,
final normalization, and output layer remain
unchanged when depth increases.

I predict the four-layer model will train
more slowly because it requires additional
computations during forward propagation
and backpropagation.

This is a prediction based on architecture,
not a measured training-time result.

### Comprehension Questions

1. Why use multiple attention heads?

Multiple attention heads allow the model to
learn different relationships between tokens
simultaneously. Each head has independent
query, key, and value projections, allowing
different patterns to be represented.

2. What is the role of the feed-forward
layer compared to attention?

Attention allows information to move between
token positions. The feed-forward network
processes each position independently using
nonlinear transformations, allowing the model
to learn more complex representations.

3. What is the purpose of residual connections?

Residual connections preserve existing
information by adding a layer's output to
its original input. They also improve gradient
flow, making deeper networks easier to train.


# Mission 07 - Bring It to Life

## Checkpoint

Status: PASSED

- Model parameters: 816,705
- GPU: NVIDIA Tesla T4
- Training iterations: 3,000
- Batch size: 32
- Context window: 64
- Learning rate: 0.0003
- Optimizer: AdamW
- Initial training loss: 4.3134
- Initial validation loss: 4.3138
- Final training loss: 1.6858
- Final validation loss: 1.8431
- Best validation loss: 1.8431
- Best training step: 3000
- Checkpoint: shakespeare_gpt.pt
- Checkpoint size: 3.41 MB
- Training time: 97.03 seconds

Both training and validation losses remained finite
and improved at every evaluation checkpoint.
The generation function crops its input to the
64-token context window and successfully generated
300 additional characters.

## Training Evidence

![Training Graph](mission07_training.png)

## Final Experiment

### Change

I compared a randomly initialized Transformer,
a trained bigram model, and a trained Transformer
using the identical prompt ROMEO: and generating
300 additional characters from each model.

### Expected Result

I expected the random Transformer to produce
unstructured characters, the bigram model to
produce recognizable character combinations,
and the trained Transformer to produce more
structured Shakespeare-like dialogue.

### Actual Results

#### Random Transformer

ROMEO:d,3u :';fJXbzDP'CnT-R-t'EaOUCdXRa;nq3CkSXp:xckJ,uuByI-ImXEg-NYS-xKl3pOwClCbMIIITP$YqsgGRpPNA,e?u.WGIcoEy;,eKeTJvJRd$PlIXcm&nNECFigwNpsIbThThN&mUawuHFgu,lZjTVFgpgXmtMm:cTq;r-HdCUejNFdFTTTu-OU'wuOoEhvcevu:Dwq&cxwFz,NygqcJ-vzee?sqmd,Bxe?Q;'?lmM-Dy?FnQTIaST$ylcNBDv:nN-;!mOPzW: ehvluXNO,TENVz-O:;UQXcu:$a

#### Trained Bigram

ROMEO:

O: asaRE:
NDUp, te othut mWdXFarnd he, preckn,
OLenthif o--wishelapiwisers we buroreanotsthelu.Whacody inde evyR:
PEdVImangENofowhas
SThind.
UCENGr url hathapr me machan fHe.
BUN d iere--d'durore cense wince m3 aroqus t avest t, methj'? m; hy?


TINSThyourBRGLONGof ind s hevalshe, ENVI an ndowe:
L

#### Trained Transformer

ROMEO:
Fir as fater, 'tway! the med that do keep:
That us I wife a will lappits by well, or the
shall priccoit; I'e king followman, you. Mystarliar:
Un ter unly and we morm: have preaden disprecio'd hore?

HENRY STARNI:
That now evend to the 'elm; for what he would wind-;
Who What this now the was down:
T

### Interpretation

The random Transformer produced meaningless
character combinations with inconsistent
capitalization and punctuation.

The trained bigram model produced recognizable
words and fragments but struggled with spelling,
sentence structure, and longer relationships.

The trained Transformer produced more consistent
capitalization, punctuation, dialogue formatting,
and recognizable words. It independently generated
a speaker heading, HENRY STARNI.

Although the output was not fully coherent, it
demonstrated that attention and context improved
the model's ability to learn language patterns.

## Temperature Experiment

### Temperature 0.5

ROMEO:
For that that the worth a morring to here than our conse,
And be a provence of the seak to seep the commines of my the conness
The prove that say to he shall we morry have proves hears with wards in the will with words thee?

CATER:
And let the word hear are of the son thee the counters of the prov

### Temperature 1.0

ROMEO:
Fir as fater, 'tway! the med that do keep:
That us I wife a will lappits by well, or the
shall priccoit; I'e king followman, you. Mystarliar:
Un ter unly and we morm: have preaden disprecio'd hore?

HENRY STARNI:
That now evend to the 'elm; for what he would wind-;
Who What this now the was down:
T

### Temperature 1.5

ROMEO:
Fir as fater; 'tnry! thus mody all olk,
Youckn,
Of I wifco--will lapviise.
IfI havorgies
That up than you, ade your laveman, you. Myst'shind.

CAPHAMBED:
Theght me mach notH Coesund; where brungshice,--
wilt wet, woess thee? which ontu'elm; fhere is headlagB oln!-
Good Whoervals:
I kNow an your bea

### Interpretation

Temperature 0.5 produced more predictable words
but increased repetition.

Temperature 1.0 provided a balance between
variation and recognizable language patterns.

Temperature 1.5 produced more unusual spelling,
capitalization, and character combinations.

The results matched my expectations. Temperature
changed the sampling distribution without
changing the model's trained parameters.

## Comprehension Questions

### 1. What three questions must training answer?

Training must determine whether the model is
learning from its training data, whether it can
generalize to unseen validation data, and whether
its generated output demonstrates meaningful
improvement.

My training and validation losses decreased,
and the generated text became more structured
than the randomly initialized baseline.

### 2. What does temperature change, and what
does it not change?

Temperature changes the probability distribution
used when selecting the next token. Lower
temperatures favor higher-probability tokens,
while higher temperatures increase variation.

Temperature does not change the model weights,
training data, architecture, or learned knowledge.

### 3. Why is this a base model, not a chatbot?

This model was trained to predict the next
character in Shakespeare's text. It was not
instruction-tuned or trained to follow
conversational instructions.

It generates continuations of prompts rather
than functioning as an assistant.

## Mission Status

COMPLETE

