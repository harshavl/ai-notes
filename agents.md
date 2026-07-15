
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
