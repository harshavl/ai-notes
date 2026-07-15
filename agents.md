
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

