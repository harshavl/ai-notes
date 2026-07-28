
Hallucination is when an LLM produces information that sounds correct and confident, but is actually false, invented, or unsupported.
Question: "Who wrote the book Deep Learning in 2012?"
LLM answer: "Andrew Ng wrote Deep Learning in 2012."
hallucination = fluent answer ≠ factual answer

RAG stands for Retrieval-Augmented Generation.
It means the model does two things:
retrieve relevant information from external documents or a knowledge base
generate an answer using that retrieved information.
``` text
Question → retrieve relevant docs → give docs to LLM → LLM answers
```
Multimodal agents are AI systems that can work with more than one type of data, such as:
text
images
audio
video

Model Providers and Documentation
OpenAI GPT Models
API Documentation: https://platform.openai.com/docs(opens in a new tab)
Model Comparison: https://platform.openai.com/docs/models(opens in a new tab)

Anthropic Claude
Documentation: https://docs.anthropic.com(opens in a new tab)
Constitutional AI: https://www.anthropic.com/constitutional.pdf(opens in a new tab)
Google Vertex AI
Gemini Models: https://cloud.google.com/vertex-ai/docs/generative-ai/learn/models

Industry Applications and Case Studies
"The Economic Potential of Generative AI" - McKinsey Report (2023)
"How Companies Are Using LLMs in Production" - a16z Analysis
"Enterprise LLM Adoption Patterns" - Gartner Research

Technical Deep Dives
"Attention Is All You Need" (Vaswani et al., 2017) - The transformer architecture
ArXiv: https://arxiv.org/abs/1706.03762(opens in a new tab)
"Language Models are Unsupervised Multitask Learners" (Radford et al., 2019) - GPT-2
OpenAI: https://openai.com/research/better-language-models(opens in a new tab)
"Scaling Laws for Neural Language Models" (Kaplan et al., 2020)
ArXiv: https://arxiv.org/abs/2001.08361

Evaluation and Safety
"Holistic Evaluation of Language Models" (HELM)
https://crfm.stanford.edu/helm/(opens in a new tab)
"Red Teaming Language Models" - Anthropic Research
https://www.anthropic.com/research

what is Prompt?
The Bridge Between Human Intent and AI Understanding.
prompt = what you ask the model
if the prompt is (x) and the model’s response is (y), we write: `P(y | x)`
(x) = prompt
(y) = output
(P(y \mid x)) = probability of output (y) given prompt (x)
Since the model generates one token at a time, a more detailed equation is:
``` text
P(y | x) = ∏_{t=1}^{T} P(y_t | x, y_1, y_2, ..., y_{t-1})
```
Meaning:
the prompt (x) provides the context
each next token (y_t) is predicted using the prompt plus previous output tokens
**prompt = conditioning information for the probability distribution of the output**
`Prompt x → Model → token-by-token output y`

Best Practices
"Template Syntax Basics for LLM Prompts" - Latitude Blog

https://latitude-blog.ghost.io/blog/template-syntax-basics-for-llm-prompts/(opens in a new tab)
"Prompt Engineering with Templates" - Pinecone

https://www.pinecone.io/learn/series/langchain/langchain-prompt-templates/(opens in a new tab)
"Managing Prompts at Scale" - Vellum Documentation

https://docs.vellum.ai/product/prompts/prompt-engineering

Foundational Papers
"Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" (Wei et al., 2022) - The paper that introduced CoT prompting
ArXiv: https://arxiv.org/abs/2201.11903(opens in a new tab)
"Language Models are Few-Shot Learners" (Brown et al., 2020) - GPT-3 paper explaining few-shot prompting
ArXiv: https://arxiv.org/abs/2005.14165(opens in a new tab)
"Self-Consistency Improves Chain of Thought Reasoning in Language Models" (Wang et al., 2022)
ArXiv: https://arxiv.org/abs/2203.11171

Chain of thought is the model’s step-by-step reasoning process used to reach an answer.

Instead of giving only the final answer, the model breaks the problem into intermediate steps.
``` text
Question: If a pen costs $2 and you buy 3 pens, how much do you pay?
Chain of thought: 1 pen = $2, 3 pens = 3 × 2 = $6
Answer: $6

chain of thought = intermediate reasoning steps before the final answer
```
The same prompt can produce drastically different results depending on inference settings.

LLM inference settings are the controls you set when the model is generating output.

They affect things like:

randomness
creativity
consistency
output length
token selection behavior
Common inference settings:

temperature → how random the output is
top-k → choose from the top (k) likely tokens
top-p → choose from a set of tokens whose total probability reaches (p)
max tokens → maximum response length
stop sequences → where generation should stop
So:
``` text
training = how the model learns
inference settings = how the trained model behaves while answering
```
A language model doesn't generate words directly. It generates probability distributions over possible next tokens.
``` text
P(token_i) = exp(z_i) / Σ_j exp(z_j)
```
This makes all probabilities:
between 0 and 1
add up to 1
``` text
Next-token candidates: {"cat", "dog", "car"}
Probabilities: {0.6, 0.3, 0.1}
```
Then the model either:

picks the highest-probability token, or
samples based on the distribution, depending on inference settings like temperature.


word embedding = a word converted into a vector of numbers
document/query → embedding vector → compare vectors → find similar meaning
vector = list of numbers used to represent information mathematically
"apple" → [0.4, -0.2, 0.9]
"orange" → [0.35, -0.1, 0.85]
"car" → [-0.7, 0.6, 0.1]
Here, "apple" and "orange" are closer to each other than to "car", so their meanings are more similar.
similar meaning → similar vectors

king - man + woman ≈ queen
Why this works conceptually:

"king" contains ideas like royal + male
subtract "man" removes the male part
add "woman" adds the female part
result is close to "queen"

king ≈ royal + man
queen ≈ royal + woman
So,
`king - man + woman ≈ queen`

Normalization cleans text for consistency by removing complexity.
Pretokenization breaks the text into smaller "words" and will be the base of what tokens will be.

Tokenization and Postprocessing
Tokenization breaks text into smaller parts called "tokens" to create meaningful building blocks.
Postprocessing applies additional transformations, such as adding tags at the beginning and end of sentences.

Tokenization Methods:
1. Character tokenization means that each character becomes a token.
This results in a small vocabulary but can be harder for downstream tasks.
2. Word tokenization means that each word becomes a token.
This retains more context than character tokenization, which makes downstream tasks easier. But it also results in a much larger vocabulary, increasing the likelihood of encountering out-of-vocabulary tokens.
3. Subword tokenization is a balance between small and large tokens where frequent words are not split and rare words are broken down.
Subword tokenization is popular because it keeps vocabulary size manageable compared to word tokenization while retaining more context than character tokenization.

Common Subword Tokenization Algorithms
Byte-pair encoding (BPE)(opens in a new tab)
WordPiece(opens in a new tab)
SentencePiece

Where Tokenization Matters:
1.Cost Control: Every API call charges per token. Understanding tokenization helps you optimize costs:
# Expensive prompt (verbose)
prompt = """
I would like to request that you please provide me with a comprehensive
and detailed explanation of the fundamental concepts underlying machine
learning algorithms, if you would be so kind.
"""
# Estimated: 35 tokens

# Cheaper prompt (concise)
prompt = "Explain machine learning algorithms."
# Estimated: 5 tokens

What Is an Embedding?
An embedding transforms a token into a high-dimensional vector - a list of numbers that captures the token's meaning, relationships, and context.

