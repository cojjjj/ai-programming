# LLM Final Project Reflection
**Tyler Deppa — CSC 2560**

# LLM Final Project Reflection
**Tyler Deppa — CSC 2560**

## Question 1: The Black Box, Opened

During Lab 2, I built a Campus Resource Assistant that used Gemini to determine when to call the `get_campus_resource_info` function. At the time, I understood how to implement the tool and receive a response, but I did not fully understand how a language model determined when a function was necessary. Building my own Transformer helped me understand the fundamental mechanisms behind that process.

When a user submits a request, the input is broken into tokens and converted into numerical representations. In my project, I created a character-level tokenizer with a vocabulary of 65 unique characters. Although Gemini uses a more sophisticated tokenization system, the underlying principle is similar. Embeddings convert token IDs into meaningful numerical vectors, while positional information helps the model distinguish the order of tokens.

Attention allows a model to weigh relationships between different parts of the input. For example, when someone asks about campus resources, a model can use contextual relationships between the request and the available tool descriptions to generate an appropriate function call.

The next-token prediction process helps explain how a model can generate structured function-call information instead of ordinary conversational text. Gemini also has specialized training and tool-calling capabilities that my model does not possess. While I cannot determine Gemini's exact internal implementation, building my own Transformer gave me a much clearer understanding of the principles that make these capabilities possible.

## Question 2: From One Dataset to Another

The difference between training on Grimm's Fairy Tales and Tiny Shakespeare demonstrates why understanding programming concepts is more valuable than memorizing specific procedures. Although the datasets contain different vocabulary, formatting, and writing styles, the fundamental architecture and training objective remain the same.

In Mission 02, I experimented with changing the context window from 8 to 64 tokens. Increasing the context window allowed the model to receive more information without changing its vocabulary. This demonstrated that context length and vocabulary size serve different purposes.

Another important example occurred during Mission 04, when I replaced the causal averaging matrix with an identity matrix. After 500 training iterations, the identity model achieved a training loss of approximately 2.4777, while the causal averaging model achieved approximately 3.0995. Initially, it might seem reasonable to assume that providing additional context would automatically improve performance. However, averaging previous embeddings can dilute useful information from the current token.

This experiment required interpreting the results instead of simply assuming that a more complex implementation would perform better. It also demonstrated that training loss alone does not establish which model generalizes better.

Understanding these principles makes it possible to apply the same architecture to other datasets, programming languages, or specialized applications without depending entirely on a tutorial.

## Question 3: AI Code, Revisited

The discussion of SlopCodeBench in Lab 4 became more relevant while completing this project. AI-generated code can be extremely useful, but successfully executing generated code does not automatically establish that its implementation is correct, efficient, or secure.

I used AI assistance throughout the development process. Some implementations became relatively verbose because they included repeated validation checks, separate experimental functions, and extensive documentation. Although these additions were useful for demonstrating the assignment requirements, a production implementation could consolidate some of these components into reusable functions.

Mission 05 provided the strongest example of why developers must understand the code they are working with. When I removed the causal attention mask, the attention mechanism continued functioning, but it could access future token positions. With the mask enabled, the total attention weight assigned to future positions was zero. Without the mask, that value increased to approximately 1,031.

A basic test runner might confirm that the output dimensions are correct and that the program executes successfully. However, those checks would not necessarily detect future-token leakage. A developer who understands autoregressive language modeling would recognize that accessing future tokens violates the training objective.

This connects directly to cybersecurity, where software can appear functional while containing serious underlying vulnerabilities. AI should be treated as a development tool rather than an unquestionable authority. Understanding the implementation allows developers to evaluate generated code, identify incorrect assumptions, and establish more meaningful tests.

## Question 4: The Honest Limitation

My final language model is significantly smaller and less capable than commercial models such as ChatGPT or Gemini. It contains 816,705 trainable parameters and was trained for 3,000 iterations using Tiny Shakespeare. The entire training process took approximately 97 seconds on an NVIDIA Tesla T4 GPU.

Despite its limitations, the results demonstrated measurable improvement. Training loss decreased from approximately 4.3134 to 1.6858, while validation loss decreased from approximately 4.3138 to 1.8431. The trained Transformer generated recognizable words, punctuation, and dialogue formatting that were largely absent from the randomly initialized model.

One particularly interesting result was that the model independently generated a speaker heading, "HENRY STARNI," without being explicitly programmed to reproduce that formatting. Although the surrounding text was not completely coherent, the model had learned recognizable structural patterns from its training data.

The temperature experiment also demonstrated that changing the sampling distribution affects repetition and variation without modifying the model's learned parameters.

Using Gemini's API taught me how to integrate artificial intelligence into applications. Building my own language model taught me how the underlying components interact, how training performance is measured, and why architectural decisions matter.

As someone pursuing cybersecurity and software development, I believe this understanding is particularly valuable. I can approach AI systems with a better understanding of their capabilities, limitations, and potential failure points. The greatest accomplishment of this project was not creating a competitor to ChatGPT, but understanding the fundamental technology that makes modern language models possible.
