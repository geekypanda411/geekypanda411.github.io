---
title: "Making RX580 Useful Again Part 1: LLMs and Text Generation"
date: 2026-01-19
categories: 
  - "llms"
tags: 
  - "ai"
  - "amd-rx580"
  - "artificial-intelligence"
  - "budget-pc"
  - "deep-learning"
  - "generative-ai"
  - "gguf"
  - "home-lab"
  - "linux"
  - "llama-cpp"
  - "llm"
  - "local-llm"
  - "machine-learning"
  - "model-quantization"
  - "offline-ai"
  - "polaris-gpu"
  - "privacy"
  - "technology"
  - "vulkan"
cover:
  image: "images/image.png"
---

## Introduction

This paragraph is just melodrama, you can safely skip it :-D!

Roughly 1.5 years back, when my personal laptop was struggling through its last few breaths, I saw a wonderful deal on a used components marketplace. A desktop with 32GB DDR3 RAM (Context 2026: If it was DDR4 I would have sold it by now and bought a house in the hills), Xeon E3 1271 V3, Nvidia K600 GPU with 1GB VRAM (Read almost E-Waste), a 750W Power Supply and an all metal chassis strong enough to dent a car (don't ask). All this for a little less than $150.

I spent about a $100 more and got myself a new brand name RX580 GPU with 8GB VRAM, did not want my first desktop discrete GPU to be a hand me down from a crypto mining rig. The following reasons made me go for a RX580:

- The price!! This purchase was made in 2023-24 time period when GPU prices were still recovering from their all time highs.

- The 8GB VRAM, at the time finding a GPU cheap enough and still have 8GB of VRAM was a big issue.

- The 256 bit memory bus, Most new entry level GPUs still use a 128 bit memory bus, which means slower VRAM access for GPU cores.

- The Linux compatibility! With my old laptop (with a discrete nvidia GPU in Optimus configuration), I had dealt with the infamous Nvidia driver issues on Linux and I did not want to go through that again.

- The side benefit: Keeps the room cozy when in use :-p

- Even the latest AAA games like Cyberpunk 2077, Witcher 3 run fine at 1080p and although with FSR!

When I bought the card and the system, LLMs were not even a consideration. If they were, I probably would have chosen an Nvidia GPU because ROCm, while making strides, is far away from CUDA and for Polaris GPU Family it just does not exist anymore. Over the last 1.5 years I have used the system to run VMs for malware analysis and tool testing, Crack Hashes and of course play games which were initially out of my reach.

Last year, I came across an open source project which looked into the eyes of my RX580 and whispered to it "You are worthy of boarding the text generation LLM train!". After that day, my RX580 changed, it confidently chewed on tokens and never looked back (Terms & Conditions Applied).

The intent of this article is to capture the journey from "I have a Polaris family AMD GPU, I can not LLM locally!" to "Does that come in Q4 GGUF?"

## The LLM Infers "Happiness" from your Token of "Gratitude"

### Some Basic Definitions

**1) Artificial Intelligence (AI)**: The broad field which covers all machines that attempt to think and act like humans.

**2) Machine Learning (ML)**: A specific type of AI which learns the rules from its training data. Compared to traditional code-based systems where a developer must manually code the rules and account for edge cases, ML allows a model to learn how to derive an output from provided input just by processing training data.

**3) Deep Learning (DL)**: A sub-category under ML which utilizes layers of neuron-like components to create a neural network inspired by the structure of the human brain, to automatically learn complex patterns and representations from data.

**4) Large Language Models (LLM)**: A specific application of DL trained on large datasets to derive context and instructions from natural human language and generate contextually relevant responses in natural human language.

**5) Generative Pre-Trained Transformer (GPT):** A specific type of LLM built on the Transformer architecture and is pre-trained with huge datasets designed to generate the next token.

Note: There are other architectures e.g. BERT

**6) Inference:** In case of LLMs, inference is the process of generating an output, token-by-token, using a trained model with read-only weights.

**7) Large Reasoning Models (LRM)**: A specific functional class of LLMs that are designed to be better at reasoning and complex problem solving than general LLMs.

**8) Retrieval Augmented Generation (RAG)**: An improvement technique that allows an LLM to reference external datasets to reduce hallucinations and upgrade the LLM’s fact base without re-training the model.

### Inference Process Flow

We start with how LLMs generate the output based on your input. This section may contain a lot of new terms, I have tried to address most of these in the [glossary](#glossary).

Below is a very basic diagram describing the inference process flow of an LLM designed to generate text. Modern LLMs are a complex behemoth and covering all details of their internals is not the objective, we just want the RX580 to chew tokens and maybe more? No, that's foreshadowing, I'll stop.

![](images/llm_inference_flow-2.png)

Let us put the above flow into words using an example input prompt "Thank You" something you might remember Sam Altman saying burns a lot of compute and energy. Let us also assume we are starting on a clean and empty session, so there is no previous context.

In this scenario we are just an average person worried about AI takeover of society and therefore are hedging our bets by being nice to these LLMs (at the start of the chat? without the LLM having provided any output? Subtle! ).

#### **Pre-Processing**

**Input Prompt:** "Thank You"

**Tokenization:** The input prompt gets broken into 2 tokens "Thank" and " You".

**Encoding:** The tokens are converted into a numerical Token ID using a static table. e.g.

```
Token ID for "Thank": 1000
Token ID for " You": 10000
```

**Embedding Lookup:** A generic but unique vector is chosen for each token corresponding to its Token ID from a static table.

```
"Thank": [0.042, -0.951, 0.221 ...]

" You": [-0.115, 0.332, -0.884 ...]
```

We have only shown a small set of numbers that compose a vector, in models like llama-3 an embedding vector for each token has 4096 numbers.

**Positional Vector Addition:** Here the position specific vector is added to the embedding vector generated previously.

```
"Thank" position Index: 0
Index 0 positional vector: [ 0.01, 0.01, 0.01 …]
"Thank": [0.042, -0.951, 0.221 ...]
ADDITION OPERATION
Final Vector for "Thank": [0.052,-0.941,0.231 ...]
```

```
" You" position index: 1
Index 1 positional vector: [ 0.02, 0.05, -0.01 …]
" You": [-0.115, 0.332, -0.884 ...]
ADDITION OPERATION
Final Vector for " You": [-0.095, 0.382,-0.894 ...]
```

Additional note, we have used absolute positional embedding because it is easier to use in an example.

This is where our first phase ends, the text has been converted in a format that the Transformer stack can operate on.

#### **The Transformer Stack** (a.k.a Decoder)

![](images/image.png)

Now that we have converted input text into a form that machines can understand i.e. Numbers, let us see how the machine does it.

It has two phases Pre-Fill & KV Cache Storage.

**Pre-Fill:** This is the stage where the input vectors are processed by using **layer normalization** (for keeping the numbers in a smaller range and stabilizing the math), **Multi-Head Masked Attention** (to obtain context from input), the **Feed-Forward Network** (to cross reference the context from input with LLMs internal knowledge base), various **activation functions** (to add non-linearity) and **residual connections** (to ensure the original input is preserved and carried forward). This happens only once for every user prompt. At this stage the input processing is almost instant because all tokens (as long as token count < context window) are processed in parallel.

```
Hypothetical Final Vector
[ 0.882, -1.054, 0.339, 0.021, -0.576 ... ]
```

**KV Cache Storage:** Strictly speaking, this is an optimization step, we trade working memory for reduced compute. Once the pre-fill phase is complete, the transformer stack has analyzed your prompt and obtained the context from it but it can not throw it away (just like you will not be able to respond if you keep forgetting what the query was). The context and calculations used are to be used again when generation starts, so the transformer layer takes all the calculated Key and Value matrices calculated for the input and stores them into memory (VRAM) for use during generation. Once generation starts, the key value matrices of every generated token are also appended to the KV Cache, this forms the basis of context and this is why the LLMs have limited context windows further constrained by the amount of VRAM available. Now you also know why memory chip (and DRAM chip, because of production priority shifts) prices have increased so much that if it was an asset class available for investing it would have outperformed Gold and Silver, despite both these metals having their own crazy run.

```
Hypothetical Key Value Pairs
Token "Thank":
Key (K): [ 0.114, 0.902, -0.441, 0.003 ... ]
Value (V): [-0.772, 0.155, 0.668, -0.229 ... ]
Token " You":
Key (K): [-0.335, 1.201, -0.098, 0.554 ... ]
Value (V): [ 0.991, -0.442, -0.116, 0.883 ... ]
```

#### **Generation**

Finally the moment you all have been waiting for, it is time to start predicting.

**LM Head:** The final vector from the last layer, calculated during pre-fill (for first token to be generated) or during previous decoding step (for subsequent generations), is passed onto the LM head. The LM head, outputs a raw score value (logits) for each and every token in vocabulary, but note that we have not converted anything back to token or token IDs yet.

```
Hypothetical LM Head Output:
[ 18.52,-5.41,-2.30, ... -8.22 ]
18.52 is the Logit for token at vocabulary index 0
```

**Repetition penalties & Temperature:** Once we have the logits, the chosen repetition penalties and temperature values are applied to modify the logits accordingly.

**Softmax:** The modified logits are then converted into probabilities, these represent how probable it is for token X to be the output. But note, we still have not chosen the final output token.

```
Hypothetical SoftMax Output:
[  0.82,   0.10,   0.05, ...  0.00 ]
```

**Top-P & Top-K:** To the probabilities obtained from softmax, we apply the chosen Top-P/Top-K values and address any probability distribution inconsistencies this may have caused.

**Decoding:** Using either Greedy or Sampling based decoding (requires a seed) we choose a token as the "generated" token. A point to note that we are still working with token IDs.

#### **Auto-regression**

This is where the predicted token ID is converted into a word and sent to the user as output. As you can see, the prediction happens one token at a time and therefore you see the LLM providing output as a stream of words and not a instantaneous dump of complete output text.

**Max Tokens, Stop Sequence or End of Text Checks:** Once we get the token ID from the decoding stage, we check:

\- If with this token our total number of tokens generated matches the Max Tokens specified.

**True** - the generated token ID is then converted back to a token using vocabulary lookup and sent as an output. The generation process is stopped.

**False** - the generated token ID is then converted back to a token using vocabulary lookup and sent as an output. In parallel the token ID is sent back to the embedding lookup stage where its vectors are obtained and now the transformer stack uses this generated token along with the context (stored in KV cache) from previous input tokens (and previous generated tokens, if any) to generate next token.

\- If this token or this token along with past few tokens together make up the stop sequence specified.

**True** - the generated token ID is discarded and the generation process is halted.

**False** - If the generated token does not correspond to the first token of the stop sequence or if this generated token together with previous tokens do not make the initial part of the stop sequence then the generated token ID is converted back to a token using vocabulary lookup and sent as an output. In parallel the token ID is sent back to the embedding lookup stage where its vectors are obtained and now the transformer stack uses this generated token along with the context (stored in KV cache) from previous input tokens (and previous generated tokens, if any) to generate next token. e.g. Let us say we chose "EnoughIsEnough" as our stop sequence. Then all tokens that can make the initial part or complete stop sequence are held from being printed. So in our case if the Nth token was "Enough" and the (N+1)th token is "Is" both will not be printed until the model gets the (N+2)th token and it turns out to be anything other than "Enough", once this check is done the previously held tokens are also sent to be presented to the user.

\- If the generated token is a special token used to indicate that the LLM has generated all the output it wanted for this input and will not generate any more.

**True** - The generation process stops and the generated special token is NOT forwarded to use as output. This behavior depends a lot on the application using the LLM so some applications may show this to the user while others do not.

**False** - the generated token ID is then converted back to a token using vocabulary lookup and sent as an output. In parallel the token ID is sent back to the embedding lookup stage where its vectors are obtained and now the transformer stack uses this generated token along with the context (stored in KV cache) from previous input tokens (and previous generated tokens, if any) to generate next token.

## To Infer you must Compile the Animal

We are close to our finish line and this one is going to be a straight forward set of instructions. The goal is to compile the magical Llama.cpp for use with a Vulkan based backend on Kali Linux.

Llama.cpp is not just for running models, it allows you to quantize them, run as an API endpoint or in CLI, finetune models, benchmark them and much much more.

Why Vulkan as a backend? Vulkan is a cross-platform API that allows developers to control the GPU for graphics processing, sort of like windows DirectX. But that is not all, Vulkan also allows computing on GPU's via its compute shaders. Its low overhead, cross-platform nature and excellent stability on Linux+AMD dGPU systems make it a great choice for running compute on these systems. While AMD has another compute framework ROCm specifically for AI workloads, its latest release does not support the RX580 so naturally we have to go with Vulkan.

Now to the terminal:

1) Installing Dependencies

```
sudo apt install cmake git build-essential vulkan-tools mesa-vulkan-drivers libvulkan-dev glslc curl libcurl4-openssl-dev radeontop
```

2) Validate dependency installation, the below command's output should have RX580 mentioned in it.

```
vulkaninfo --summary
```

3) Clone the repo.

```
git clone https://github.com/ggml-org/llama.cpp.git
```

4) Go into the folder and build using cmake.

```
cd llama.cpp
cmake -B build -DGGML_VULKAN=1
cmake --build build --config Release -j <No. Threads>
```

You will find the compiled binaries in the "<path>/llama.cpp/build/bin"

Below is a quick test run of a small but surprisingly capable (for its size) IBM Granite 4.0 Tiny.

![](images/screenshot_2026-01-19_07_45_35-1.png)

![](images/screenshot_2026-01-19_07_46_01.png)

## Models: What, Where and How?

We are ready to roll with llama.cpp now but where do we get the models from and what models?

### Where?

Like the way you would head to github for open source projects, for models available to download you would head to [huggingface](https://huggingface.co). It is the AI hub, you can access their free courses, download models, quantized versions of these models and even uncensored models (i.e. models which have had their guardrails removed and will generate answers without moralizing or refusals).

### What?

What model you would be able to run locally depends on your GPU's VRAM size (If you want to run it all on the GPU and get the best performance possible) or on the combined size of your GPU's VRAM + System RAM (If you are ready to take a performance hit). But you won't just be running the model on the system, you'll have to leave some RAM/VRAM for context, OS, Graphics etc.

- The size of a 8 Bit Quantized N Billion parameter text generation model is generally around N GB give or take 1-2 GB (generally give, due to metadata, partial quantization etc.)

- For local use cases you can choose between 4 Bit to 8 Bit Quantized models without any significant quality drops.

- Keep in mind that llama.cpp uses models packaged in the GGUF format so look for quantized GGUF versions of the model you want to run.

- Based on my experience [Unsloth](https://huggingface.co/unsloth), [bartowski](https://huggingface.co/bartowski) and [LM Studio](https://huggingface.co/lmstudio-ai) would have any mainstream model available in the GGUF format at almost all quantization levels. A big thanks to them.

What model to use? It depends on your usecase and the speed with which new open models get released, there is no point in me putting model names here. Research, google, check reddit, check twitter... you will find people talking about their experience and that should give you some idea. Read the original model's model card (the introduction page), also the model cards for the GGUF versions. You will find prompting templates and any additional information you need to take into account. Based on my experience, the [Qwen](https://huggingface.co/Qwen) family of models has not disappointed me, specifically if you see their ability to code vs the parameter count. Should go without saying, but do not expect a 7B parameter Q5 Qwen model to beat claude or ChatGPT.

For cyber security people, most models will be fine with clearly defense oriented prompts but you may face refusals if the model's guardrails are triggered, you can either look towards running uncensored models or trying to coerce the model using various prompting [techniques](https://llm-interrogation.info/) (jailbreaking).

### How?

Once you have downloaded the model, starting is easy, in your terminal enter:

```
/path/to/llama.cpp/build/bin/llama-cli --help
```

Understand the options available, for my environment I use the following with "llama-cli" as per requirement, post this go ahead and play with the server/cli and others. :

\--flash-attn : Helps reduce VRAM usage and improve performance. This optimization works with most modern model architectures (like Llama, Mistral, Qwen, etc.). It does not require a special version of the model file. If you enable it for an unsupported architecture, llama.cpp generally ignores the flag and falls back to standard attention without crashing.

\--prompt <Initial Prompt> : Initial input to the model.

\--file <path> : path to a file containing the prompt.

\--n-gpu-layers <num> : Number of model layers to keep in VRAM. The rest are offloaded to system RAM and CPU does the processing. Start with a high number like 100. llama.cpp is smart enough to realize the model only has say 32 layers and will just load all of them. While it tries to run, you will see a line similar to "llm\_load\_print\_meta: n\_layer = <Some Num>" here <Some Num> is the number of layers. Based on this info you can start reducing the number of layers to be kept on GPU VRAM. You will keep seeing Out Of Memory (OOM) error, until you choose a number your GPU can fit.

As we discussed before, leave some GPU VRAM space for KV Cache (by lowering the --n-gpu-layers value further), something around 1-2GB. Your token generation speed will see huge improvements compared to having KV cache on system RAM due to PCIe and memory access bottlenecks discussed earlier.

\--model <Path to Model File> : Path to the GGUF file of the model you wish to run.

Note: Test the below two for your usecase, I would suggest not going below q8 for simple/non-context heavy tasks and not going below f16 (default) for tasks with heavy dependence on context.

\--cache-type-k <Choice of Quantization for K>

\--cache-type-v <Choice of Quantization for V>

## Glossary

#### **The Building Blocks**

**1) Tokens:** A token is a discrete unit of text (word, part of a word or even punctuation and spaces) that is used to process language by most LLMs (Byte-Level Models are an exception).

**2) Vectors:** In case of LLMs, a vector is a list of numbers representing a point in a **high-dimensional space** e.g. \[7,4,5.6,3.2,5\] would be a point in 5 dimensional space. That is a loaded definition so lets break it down further with an example.

If you describe an apple as: "Apple is a fruit which grows on trees, is round-ish, usually Red, is sweet". You have just described apple using 5 features i.e. Type, Source, Shape, Color, Taste. If you came up with a numbering system for all potential feature values for every feature and create a list of those numbers, in apple's case it might look something like \[2,4,1,3,4\]. If you look at this list carefully we have just created co-ordinates for a point in a 5 Dimensional space. While in the example I have used integers, if you used decimals you could also express something like "Mostly red but with some green and yellow", the number space is infinite and so is the real world.

Similarly, in case of LLMs a dimension means a feature. Why do this? Because due to your numbering system, all fruits that are round-sh will be relatively close to each other in 5 dimensional space thereby representing the relationship among themselves.

In deep learning and LLM development, unlike ML, we do not specify what features to use because that is tedious. Instead we specify the number of features (i.e. ways to describe a token) that can be used and the model figures out what features to consider. Most of these features chosen by the model do not even make sense to humans.

**3) Parameters & Weights:** While the two terms are often used inter-changeably, weights and parameters are technically different. Weights are a subset of Parameters, to understand let us look at the most basic math a neuron in a Neural Network does:

```
y = wx + b
```

y is the output vector

x is the input vector

w is the weight of that neuron i.e. How much importance should the input be given in the output of that neuron.

b is the bias i.e. an additional additive that changes the output.

Parameters of a Model = No. of weights in the model + No. of biases of the model

Weights do not store explicit information as you can see, it is just a mathematical number. Weights store the transformational rules, derived from training data, that take the input and transform it into output in conjunction with other components of an LLM.

The reason parameters are often interchangeably used with the term weights is because weights (in terms of count) constitute a large part of parameters, whereas, biases (in terms of count) are a very small number comparatively.

To understand the performance impact of parameters with an analogy, the parameter count of the model can be understood as the number of pages in a book. If the book is well written (If the model is well trained) more number of pages mean more information (more number of parameters mean better output). Similar to how a bigger book will take longer to read compared to a smaller book, on the same hardware, a larger LLM will take longer to produce output compared to a smaller LLM.

**4) Context** Context in terms of LLMs refers to the background information that an LLM has to generate the relevant output. It is different from the fact base that an LLM has (in form of its base) e.g. Even if you have read everything that the field of AI has to offer (theory, code, implementations, case studies, use cases etc.) me asking you to use "AI" and do something would have no meaning until you have context that tells you "what?" something means.

In case of humans, one may not even need their friend to complete the sentence "I am going to the bank" and immediately know that he/she is talking about that beautiful river bank near his house. How? because you have historical context built up of audio, visual and location specific cues. To an LLM that does not have this context this would not be possible, even a stranger might struggle unless they belong to the same locality and think your friend is talking about bank as in the financial institution.

Side note, historical context (whatever may be the source: conversations, shared experiences, audio, visual etc.) allow us to communicate with each other in lesser number of words than would otherwise be necessary, but can also lead to misunderstandings when the underlying context loses validity .

**5) Context Length:** Over the last one year you would have heard increasingly large context lengths 32K, 128K, 1.2M etc. Context length is the number of tokens (both input and output tokens combined) a model can keep in its current working memory (separate from model weights, called KV Cache or Key-Value Cache), this is important as tokens in memory form the context that LLM uses to respond to your inputs. Smaller context lengths would mean the LLM will start forgetting past inputs/outputs and the output will seem disjoint. Larger context lengths mean the LLM's answers will take into account more of the previous context/discussion and therefore will be more relevant. Although context lengths do not solely depend on available VRAM, it is an important factor and so on low VRAM hardware your effective context length will be dictated by the VRAM amount available after loading your model.

As context length has shown itself to be important in enhancing LLM output quality, the problem of VRAM constraint has received a lot of attention and there are several ways to tackle it, albeit, with tradeoffs.

\- **PagedAttention**: This is a technique used in enterprise high usage environment. The model stays entirely in VRAM (if you have enough) and the context (KV Cache) stays in VRAM until VRAM is consumed. Then like swap in linux, the older parts of the context are moved into system RAM. If this older context is required it is fetched back from RAM over PCIe. As always the tradeoff is speed. Anything that fits in a VRAM on a GPU using HBM3 memory can be fetched by the GPU cores at speeds higher than 3000GB/s in case of Nvidia H100. Now compare this to the measly theoretical maximum of 16 GB/s and 32 GB/s bandwidths for PCIe 3.0 and PCIe 4.0 x16 bidirectional links respectively. Even if you have PCIe 5.0 compatible hardware, the theoretical maximum bandwidth for x16 link is 64 GB/s in one direction. To add to this, a DDDR5 dual channel RAM configuration would provide a bandwidth in the neighborhood of 50 GB/s.

\- **Layer Offloading**: On consumer side, i.e. my side in this article, we have a technique that splits the model layers into those that fit on the GPU's VRAM and those that are kept on the system RAM, KV cache (and by extension the context) is split accordingly as well. In this, computations related to the layers in GPU VRAM are done by GPU cores which then hands off results of those layers to CPU (since layers depend on previous layers for input) and the CPU completes the rest of the calculations. As you can see, the use of CPU, which is very slow for parallel processing, means a slower output.

You may ask why not just shift layers from System RAM to GPU VRAM (and layers from VRAM to RAM) and make the GPU cores execute them. The problem with that is for every output token, all layers need to be computed. This would mean loading and unloading the layers again and again for every token. Looking at the bandwidths that consumer hardware offers, specially PCIe, this process would take too much time and will be slower than CPU processing the layers from RAM. Especially for anyone in the same boat as me (i.e. running DDR3) the bandwidth available is much lower than DDR4/5 and the performance will take a hit.

I would however like to point out an exception seen in two product classes at the moment. The exception is shared memory and I am not referring to the "Shared Graphics Memory" that you see in task manager, that still faces the same constraints as mentioned earlier. I am referring to the Unified Memory as used in Apple Silicon based products and AMD's Strix Halo processor based products. These two offer true shared memory where both CPU & on board GPU have same access to the system memory without the need for communicating over PCIe. In this scenario the GPU does the execution of all layers as all of these layers are available at same bandwidth. In case of AMD's Strix Halo, you can even pre-define how much system memory is strictly allocated to GPU and CPU.

#### **The Architecture and Processes**

**1) Tokenizer:** A tokenizer uses statistical algorithms (e.g. Byte Pair Encoding), on a large dataset of text and the objective is to generate a vocabulary of X Number of tokens (X is specified beforehand). Once a vocabulary is ready, it is fixed during training time so the model can not make changes to it. Important to note that a tokenizer can vary from one model to the other.

**2) Tokenization:** The process of converting input words into Tokens using a tokenizer and a fixed vocabulary e.g. the word "smartphone" may be broken into two tokens "smart" and "phone" using a Tokenizer. There is efficient tokenization which considers space as part of neighboring word e.g. " car" would be one token and there is inefficient tokenization which considers space as a separate token so " " and "car" would be two different tokens. The advantage to efficient tokenization is reduced number of tokens and therefore reduced context usage.

Now you may be wondering, isn't considering the space and "car" together as one token problematic? Won't we need a vocabulary that contains "car" and " car" and similarly for other tokens? There are reasons for it. In normal text, almost every word has a space before and after it, therefore combining space with words reduces token count and by extension the processing required in the later stages. Additionally, even if the vocabulary were to increase by say 2 times because of this approach, it would still be small compared to the rest of the model and the processing advantages outweigh the tradeoff in terms of size.

**3) Encoding:** Since computers do not understand words, the tokens need to be converted into numerical values called Token ID. This is done by cross referencing the token at hand with a vocabulary to obtain the corresponding numerical value. You may think, that keeping every word known to humans in a vocabulary file would mean huge file sizes. But this is where sub-word tokenization comes in, if you keep parts of a word in vocabulary those same parts can be used when a different word is to be encoded, thus reducing vocabulary file size.

**4) Embedding Lookup:** Once we have the Token ID the input embedding layer looks up the corresponding vector from its static table. This vector is generic and contains no context information in relation to the sentence you input.

**5) Positional Encoding:** To give a bit more context to the model the vector obtained from embedding lookup is mathematically combined with the positional vector of the token in the sentence. There are two ways to do it, one old and one new.

The old way, **Absolute Positional Encoding**, is to add the positional vector to the embedding vector for that token. It is simple but it relies too much on the absolute position of the token, whereas, in language it does not matter so much. e.g. In "A man flew to the stars" the important part is that "man" is next to "flew", if we lengthen the sentence to "On a dark moonless night, a man flew to the stars" it does not change the meaning of "man flew" and the meaning is still the same just with more details around the context. As the positional vectors are tied to the position index, addition makes it difficult for the model to identify that the relationship.

The modern way, **Rotary Positional Encoding**, is to multiply the token's embedding with an appropriate rotation matrix. The idea is to preserve the relative distance, using rotation as the means, between tokens regardless of their absolute position. e.g. If we apply RoPE to the same example as before, the rotation angle difference between "man" and "flew" will remain the same irrespective of what absolute position they occupy.

**6) Decoder:** In case of GPT based models, decoder refers to the entire main stack of hidden layers also known as the Transformer stack. The transformer stack is made of layers of neurons and is responsible for acquiring context from input vectors, storing calculations and generating a final contextualized vector.

**7) Attention:** In 2017 Researchers from google dropped a landmark paper titled "Attention is All You Need" which laid the foundation of the deep learning architecture known as Transformer. Yes, this is the same transformer as the T in GPT.

While the mathematics of the concept might seem a bit daunting the general idea behind the concept is identifying relevance. Attention basically allows the model to identify relevance of one token with respect to the other, this exercise then results in generating context around the token.

When we, as humans, listen to a sentence and try to figure out the meaning we try to understand how relevant every word is to the sentence. We have the additional audio-visual and location specific context to aid our understanding but LLMs as of now do not.

If you give a deep learning model, that only understands each word individually, the complete statement from our context definition i.e. "I am going to the bank with this new fishing rod I purchased!", it would still get confused because it could not link bank to a water body, maybe due to the prevalence of the word "bank" as a "financial institution" in its training dataset. This is where attention would come in handy, it would allow the tokens for "fishing rod" to override the meaning of bank from a "financial institution" to a bank of a water body.

In case of models with an encoder only architecture, like BERT, a sub-type of attention called **Self-Attention** is used. In Self-Attention relevance of each token in the input is calculated with respect to every other token, irrespective of whether the other token comes before or after. These models were designed for deep understanding and analysis.

In case of models with a decoder only architecture like GPT, **Causal Attention (a.k.a Masked Attention)** is used. The rule that differentiates it from self-attention is that the model can not look ahead. This basically means that for every token relevance is calculated only for token that come before it e.g. in a sentence "The cat is grey", for the token "cat" only the relevance of token "the" will be checked w.r.t the token "cat". But this also means that in case of token "grey", relevance of all other tokens (because all come before it) will be checked. This relevance check is a mathematical equation and the resultant vector contains the context that needs to be derived from tokens that came before, therefore, the resultant vector for token "grey" would contain the context from the entire input "The Cat is Grey". This last vector is what the LM Head is connected to.

The GPT architecture, to be exact, uses a form of masked attention called **Multi-Head Masked Attention**. In multi-head masked attention the embedding vector input is broken into chunks (called heads) and each head undergoes its own self-attention calculation on specific chunk of data. In the end all of these results are concatenated to obtain the output. From a logic point of view, multi-head masked attention allows the model to capture the context from multiple perspectives for a better overall understanding. As an analogy, in case of a DIY weather station if you have only a temperature sensor all you will get is the current temperature, that alone does not convey the entire weather situation. If you add a pressure sensor, humidity sensor, wind speed and wind direction sensor the final output of all of these will give you a much more complete picture of current weather situations.

**8 ) Flash Attention:** No need to take out the pitchforks, this is not another type of Attention. It is just a smarter way to perform calculations required by attention. For a current length (Input Tokens + Output tokens so far) of size N the resultant attention score matrix has a size of NxN.

```
Raw Attention Score Matrix = Q x Transpose(K)
Dimensions N x N

Attention Weights = Softmax(QxTranspose(K))
Dimensions N x N

Contextualized Data = Attention Weights x V
Dimensions N x D
```

Legend:  
Q = Query Matrix (i.e. What am I looking for? The Needle)  
K = Key Matrix (i.e. What do I have? The Haystack)  
V = Value Matrix (i.e. The actual meaning. The actual Needle Found)  
N = Actual current length (Input token count + Output token count so far)  
D = Number of Features

For a current length of say 32000 the raw attention score matrix would have 1024,000,000 elements which is huge. Instead of computing and writing the entire NxN matrix to VRAM, flash attention partitions the Query, Key and Value into smaller Tiles (basically matrices) that would fit entirely in the GPU's SRAM (Much much faster than GPU's VRAM) tile by tile. It then calculates tile by tile.

But you may be wondering "How is Softmax able to work accurately without the overall matrix needed to calculate the denominator?" and for that flash attention uses Online Softmax which allows it to calculate softmax for a single block and then update the result when the softmax of next block is calculated.

To understand with the example of 32000 current length (N) and considering a model with 4096 features (D). We have to understand that the matrices Q,K,V are already in VRAM by this time.

If we do not use flash attention:

No. of elements in Attention Weights: NxN : 1024,000,000

All these will need to be saved to VRAM before they can be multiplied with matrix V. And this is just for one head, we discussed earlier how models use Multi-Head masked attention, in which case each head requires this intermediary calculation and the total number of elements in all intermediary attention weight matrices would be Number of heads x N x N, assuming the use of FP16 for these values and 32 heads the total VRAM requirement just for these would roughly be 64GB.

If we use flash attention:

We bypass the need to keep the intermediary attention weight matrix of dimensions NxN in VRAM and instead as the tiled calculation completes we are left with the contextualized data matrix of size NxD in the VRAM. At higher current lengths N is almost always much larger than D which is a fixed value set at the time of training. For our example, this NxD matrix would have a size of just around 260MB since the final contextualized matrix is a single matrix representing the combined context obtained from all heads. I call that a huge VRAM saving.

A real world analogy would be you trying to solve a complex mathematical equation on a napkin. You do not have enough space to write so you do a lot of (as much as you can handle) math mentally.

Note: Just because you have flash attention enabled does not mean you can fit 200K tokens. Flash attention just prevents the calculation from taking up too much memory, you still have to save the KV pairs in KV cache.

**9) Language Model Head:** The LM Head is a layer that comes after the transformer stack and is connected to its last layer. It essentially converts the output vector of the last transformer stack layer from model dimensions to vocabulary dimensions. The individual values in the LM Head's output are known as Logits.

**10) Logits**: These are raw scores (i.e. can be -ve, +ve or zero) corresponding to each and every token IDs in the vocabulary. Using a function (e.g. Softmax) these raw scores are converted into probabilities (i.e. can only be between 0 & 1) which basically define the probability of each token in the vocabulary to be the next output token.

**11) Decoding:** This is not directly related to the transformer stack (a.k.a decoder) and is the process of choosing the output token ID from the probability mapped output of softmax.

Decoding can be done using **Greedy Decoding** which basically means you take the one that is most probable as per probability distribution. But it makes the model output seem very robotic and repetitive.

Sampling based Decoding can also be used, in which case the next token ID is chosen in a semi-random manner where the probability of a token being chosen is proportionate to the probability value as output by softmax.

As an analogy for **sampling based decoding**, consider that someone is shuffling a deck of 100 cards, there are 56 Red cards, 30 Black Cards, 10 Blue Cards and 4 Green Cards in the deck and you have no way of seeing the card color until you select one, the shuffling is random. In such a scenario while you are picking a card randomly, the probability of it being Red is still high and dictated by the sheer majority of those cards in the deck.

In case of LLMs, because of the embedding, similar tokens would be closer in the high dimensional space and therefore would have higher probability than something totally unrelated and therefore the chosen token will in most situations not be completely irrelevant to the input.

Why Sampling based decoding? Because it introduces a bit of randomness to the output. Enough to make the output seem less robotic but not enough to make the output completely useless. It also prevents the model from spiraling into a continuous repetitive output loop.

**12) Feed-Forward Network:** These are the layers that contain pre-learned frozen weights and represent the LLMs knowledge base i.e. the concepts and facts it has derived from its training data. Feed-Forward networks have been part of deep learning models long before LLMs even were a thing. As an analogy, if someone instructs you to pick up a metal can that has boiling water you derive what that means and for it what physical movements you will have to make but the underlying fact base in your brain is the one that tells you "the can has boiling water, it is metal, it will be hot, use appropriate gloves/tongs or say no" that job in LLMs falls onto the feed-forward network.

**13) Layer Normalization:** It is an operation that is carried out before every self-attention block and before every feed-forward block to bring the vectors back into a suitable smaller range. Since most operations in a Transformer stack are matrix multiplications, the values can quickly become too big, by re-normalizing them into a smaller range we avoid huge calculations and keep the math stable (i.e. keep it from mathing too hard).

In terms of techniques, there are two main ones **LayerNorm** & **RMSNorm**. In case of LayerNorm you center the values of a vector around zero (by subtracting mean) and then divide by standard deviation to restrict the values to a smaller range, in this case most land between -1 & 1 making calculations easier. In case of RMSNorm, used in llama, you only divide by standard deviation and skip the "centering around zero" part. It pulls the numbers into a smaller range but the mean is not forced to be zero. RMSNorm has been found to be computationally faster (since we skip one entire step out of two in LayerNorm) and works as well as LayerNorm.

**14) Residual/Skip Connection:** It is an architectural component that adds the original input of a layer to its output. Mathematically it can be represented as:

Overall Output = Original Input + calculated output of the layer

It has two main advantages:

1. It stabilizes training and solves the problem of vanishing [gradients](https://www.youtube.com/watch?v=P6sfmUTpUmc) allowing the error signal, during [back propagation](https://www.youtube.com/watch?v=VMj-3S1tku0), to travel unaltered to the very first layer. This facilitates updation of weights in the first layer irrespective of the network depth.

3. During inference, it ensures that the vector representation evolves gradually thereby preserving the core semantics.

Let us look at an analogy, assume that a client of yours asked your team to make a wedding plan for them. You make a plan and share it with your team member without telling them the client's ask assuming they will figure out from the plan you have drawn , they look at the plan and then using their own ideas of how this client's wedding should be, redraw the entire plan from scratch. This continues with all the colleagues and by say 10th colleague the wedding plan would have turned into a year round party with no mention of wedding and wedding rituals anywhere. To avoid this from happening in real life, as you would agree, it is important to keep the team updated about the client's ask so that the common objective is not forgotten while brains are busy working on ideas, operations and management. So in this case it would mean that you convey not just the plan you created but also the input from client and then every other colleague adds improvements onto it. This is what a residual connection does for LLMs during inference time.

**15) Activation Functions:** Based on what we have already seen, the calculations that take place within a layer are inherently linear (y=wx+b), so stacking 10 or 100 of these directly would still result in one big linear calculation. If you run this, all it is good for is heating your room. To add non-linearity and allow the model to take on the properties of (approximate) complex functions and extract features we use mathematical operations that are applied element wise to the output of a layer. These functions are called Activation Functions. Over the lifetime of transformer architecture there have been various activation functions that have been used, below are some of these:

\- **Rectified Linear Unit (ReLU):** This is the simplest, the output is zero if the input to this function (i.e. output of a layer) is negative otherwise output is basically unaltered input. It takes a "all or nothing" approach and sometimes leads to parts of neural network to shut down and stop learning because their output was negative and ReLU made it zero. Considering that the dominant operation in case of neural networks is multiplication you can imagine how significant the impact of having a zero value would be (anything\*0 == 0). This would be the equivalent of telling a kid either pass or fail for their Nth class results without subject wise scores. The results will be published quickly but would not be of any help to the child since they do not know where they need to put in more effort and what their strong points are.

\- **Gaussian Error Linear Unit (GELU):** This function is probabilistic in its behavior and allows the model to learn more complex patterns. While its behavior for positive inputs is somewhat similar to ReLU, unlike ReLU it does not zero out the output for all negative values. Smaller negative inputs result in an even smaller negative output but more negative numbers result in an output that approaches zero.

\- **Swish Gated Linear Unit (SwiGLU):** This one is computationally more expensive but allows the model to much more complex patterns. Here the input is passed through a function with a gating mechanism (typically using a sigmoid function) the output of which is between 0 and 1, this output is then multiplied with the input to get the final output. If the output of sigmoid function is 1 the entire input value is passed through, if the output of sigmoid function is 0.35 then the overall output will be 35% of the input.

**16) Quantization:** Standard pre-trained LLMs store their weights in high precision floating point formats (FP16 now but used to be FP32 earlier). Each weight takes 2 Bytes (4 Bytes with FP32), when such a model is to be loaded for inference it requires a lot of VRAM (depending on the parameter count).

What research has identified is that LLMs retain a lot of their capabilities even if the weight is represented using low precision integers e.g. 8-bit Integer. This results in the weights using a fraction of its original VRAM requirement and therefore being less costly to deploy without significantly degrading output quality.

The process of converting the weights from high precision floating point to lower-precision data types is called quantization and the resulting model is called a quantized version often represented with a Q<bit count> in the name. The industry and academia suggest that there is an unnoticeable amount of capability degradation between fp16 and INT8 so for all general use cases the models output with the same precision/accuracy. When you start going further down the road the model will start showing signs of output degradation and INT4 (or Q4 in file name) is the point after which the model starts to show significant degradation.

To understand this with an analogy, consider a High Definition RAW Picture you clicked using a DSLR, for the analogy let us say it is 24 Mega Bytes in size (Your FP16 Weights). You convert the file from RAW to JPEG format keeping the resolution same, this conversion is technically lossy but for human eyes it does not make much difference, the file size comes down to 6 Mega Bytes (INT8 Weights). You now reduce the JPEG export quality (Those who have used GIMP or Photoshop would know the slider I am referring to) to say 80% and still for 95% of people the picture will still look OK and probably worthy of being posted onto a social media site. If you keep on decreasing the JPEG export quality you will end up at a point where you will start seeing it degrade. In this scenario the pixel count (similar to LLM parameter count) stays the same but image size (LLM Weights Size) keeps on reducing, at first the difference is negligible but after a point it starts to become prominent.

A similar concept applies to KV Pairs as well, you can quantize the KV pairs down to INT 8 without any noticeable degradation in quality for simple chats. However, if you are using the model for tasks that require it to rely heavily on minute context details (e.g. coding, tool calling etc.) quantizing KV cache has been a bad experience.

#### **Inference Time Controls**

**Inference Hyperparameters** are a set of parameters (knobs) available at inference time to adjust the models output without changing weights (which you anyways can not as they are loaded read only). These belong to 3 main categories Creativity Control, Repetition Control, Structure Control and Reproducibility Control. Some of the most important/commonly available ones are mentioned below:

**1) (Creativity Control) Temperature:** It is a scaling factor applied to logits (i.e. the raw scores refer (0) Decoding) before passing them onto the softmax function.

The logits are divided by the chosen temperature values so if the chosen temperature is

**T<1** : The differences between raw scores of various tokens get exaggerated, since dividing by a number smaller than 1 results in output being larger than input. This translates into increasing probability of previously higher probability tokens and therefore increasing the chances of them being chosen. To the user this would make the output seem more robotic and less creative.

**T>1** : The differences between raw scores of various tokens get reduced, since dividing by a number larger than 1 results in output being smaller than input. This translates into decreasing the difference between probability of previously higher probability and lower probability tokens, thus increasing randomness of output and the potential of the output feeling more creative.

**2) (Creativity Control) Top-P a.k.a Nucleus Sampling:** This hyperparameter is applied after probabilities have been calculated and before a token is chosen. It limits the final set of tokens to be considered by the decoding stage (refer The Architecture and Processes | 10), this limitation is applied based on Top-P value e.g.

If Top-P is selected at 0.85, the model goes down its entire vocabulary-probability pair list (in descending order of probability) and starts adding up their probabilities, the point at which sum becomes equal or a little more (in cases where adding probability of next token would make the sum larger than 0.85) it cuts the list off and then only the tokens that together make up 0.85 (including the last token, the probability value of which increased the sum beyond chosen top-p) of the probability distribution are considered by the decoding algorithm.

A point to note is that decoding (refer The Architecture and Processes | 10) can not work on a set whose probability distribution sums up to less than 1 (Sum of all Probabilities should be 1). To tackle this, the probability distribution of the set of chosen tokens is re-normalized so that it sums to 1.

This is generally considered as a smarter approach since it depends on how sure the model is about a token (i.e. how high of a probability value the model assigns to that token). So if the model has assigned 5 tokens (of vocabulary) a probability value of 0.19,0.18,0.17,0.16,0.15 and the remaining 0.15 is distributed among the rest of the vocabulary. After application of a 0.85 Top-P only these 5 tokens will remain as an option for the decoding algorithm.

**3) (Creativity Control) Top-K:** This is a simpler and a more blunt hyperparameter, it limits the choice available to the decoding algorithms (refer The Architecture and Processes | 10) to a set of top K number of tokens with highest probability. Like Top-P it applies after the probabilities have been generated for all tokens in vocabulary, generally, adjusting Top-P is preferred over Top-k.

e.g. If Top-K is set to say 50 then only the first 50 tokens from a list of all tokens, arranged in descending order of their probability, will be considered. Again, as with Top-P, before the decoding algorithm can be used, the probability distribution of these chosen 50 tokens has to be re-normalized so that it adds up to 1.

**4) (Repetition Control) Frequency Penalty:** Sometimes an LLM may get stuck in a loop where they continuously repeat words or phrases, we have talked about Greedy Decoding increasing the chances of this happening. To discourage this behavior we introduce a penalty based on how many times the token has already appeared in the output. It is similar to how your language teacher may object, while you are answering, when you reuse a word multiple times enforcing vocabulary variety and style control.

Behind the scenes, the frequency penalty achieves this by lowering the raw score (logit) of a repeated token by subtracting the penalty value calculated based on number of times the token was repeated.

**5) (Repetition Control) Presence Penalty:** Similar to frequency penalty, however, it applies a fixed chosen value in all cases where the token has already appeared once. It does not increase with repeated usage of the token and prevents the model from dwelling on a subject.

**6) (Structure Control) Max Token:** This is the user selected hard limit of tokens that the model can generate in response to the input even if the output is incomplete. The hyper parameter does not make the model frame its output more concisely, it just cuts it off at the max token mark. If you want a concise but complete output or want the model to structure an output a certain way/format you have to tell it in the prompt.

**7) (Structure Control) Stop Sequence:** It is a specific string of text that, if generated, causes the model to stop immediately. It is implemented by the decoding loop and therefore if the stop sequence is a complex word the decoding loop will need to check the current and last few tokens to see if together they make the stop sequence. Think of it like an equivalent of the safe word concept.

**8) (Reproducibility Control) Seed:** Those familiar with cryptography will see this coming, computers do not generate truly random numbers and so they need a starting point or seed to feed into the Psuedo-Random Number Generator. This generator is also used in the sampling based decoding process (refer The Architecture and Processes | 10). You may see some DFIR potential in this for situations when suspect says "The LLM made me do it!". But the sad reality is, even if you keep all the other available hyper-parameters and the model weights same (i.e. the model in use was not updated in the backend or the hardware it is running on has not changed) and then use the same seed and prompt, it may not generate the exact same output due to a simple driver change at the LLM backend.

## The End

We covered a lot of ground but there is lot more, do remember that the field is effectively at warp speed, every day there are new papers/techniques and model launches. So these details may not stay relevant for long but the idea is to peak behind the curtain and that we surely did. More is on the way, until then hack the planet!
