# GenAI in Python Tutorial

A companion tutorial repo for learning Generative AI development in Python, built around the OpenAI API: API keys, no frameworks, the model as the backend of your own apps, plus the handful of advanced concepts you need to make those apps real. Every notebook starts with an "Open in Colab" badge and (except the Hugging Face module) is committed with real, executed outputs, so it reads like an article before you run a single cell.

Default model in every notebook: `gpt-5.6-luna`, the small, cheap model of the current generation (about 0.20 USD per million input tokens, 1.20 USD per million output). The decision-models notebook uses `gpt-6-luna`, because the Decisions API runs only on it. Running a whole notebook costs cents.

## Languages

The notebooks are written in English. The whole course is also available in two translations: the explanations and the code comments are translated, while the code, the prompts and the saved outputs stay exactly as in the English original.

- 🇨🇿 **Čeština:** [`translations/cs/`](translations/cs/)
- 🇸🇰 **Slovenčina:** [`translations/sk/`](translations/sk/)

Each translated notebook has its own "Open in Colab" badge. The translations were made with AI (Claude) and checked automatically so that only comments changed in the code; where a phrase is unclear, the English original decides.

## Modules

The advanced modules (3 to 10) go from the simplest concepts to the toughest: app plumbing first, function calling second to last, open-source models last.

| # | Module | What it covers |
|---|--------|-----------------|
| 1 | [Absolute Python Essentials](1_absolute_python_essentials/1_absolute_python_essentials.ipynb) | Core Python: variables, strings, control flow, functions. No API key needed |
| 2 | [Seven Small Apps, One API Call](2_basic_project_examples/2_basic_project_examples.ipynb) | One notebook, seven sections: the one text call and its knobs (role, streaming), plant ID from a photo, recording to notes, messy text to JSON, a fairytale with voice and picture, plain-English questions to SQL, ticket notes to a knowledge-base article |
| 3 | [Conversations, Caching, Batch, Moderation](3_conversations_caching_batch/3_conversations_caching_batch.ipynb) | Keeping conversation state three ways, prompt caching, the Batch API and flex tier, the moderation endpoint |
| 4 | [Basics of Prompt Engineering](4_basics_of_prompt_engineering/4_basics_of_prompt_engineering.ipynb) | Reasoning effort and verbosity, clear instructions with reasons, roles and structure, few-shot, reducing hallucination, chaining calls |
| 5 | [Structured Outputs](5_structured_outputs/5_structured_outputs.ipynb) | Pydantic + `responses.parse`, what is sent under the hood, enums, optional fields, nested lists, refusals |
| 6 | [Retrieval-Augmented Generation (RAG)](6_retrieval_augmented_generation_RAG/6_retrieval_augmented_generation_RAG.ipynb) | Embed, store, search, generate, built by hand with pictures of each step; top-k; grounded answers |
| 7 | [Fine-Tuning](7_fine-tuning/7_fine-tuning.ipynb) | What LoRA changes inside a model (shown with numpy), behaviour vs knowledge, what it costs on OpenAI, hosted and on your own GPU, and why you will rarely need it. CPU only, no API key |
| 8 | [Built-in Tools](8_tools/8_tools.ipynb) | Web search, code interpreter, file search (hosted RAG), image generation, remote MCP, combining tools |
| 9 | [Function Calling](9_function_calling/9_function_calling.ipynb) | The two-sided flow, the loop that runs your functions and hands results back, `tool_choice` |
| 9b | [Decision Models](9b_decision_models/9b_decision_models.ipynb) | A third thing a model can do, decide: the Decisions API (yes/no, choice, score with probabilities), thresholds, a decision model as the gate next to function calling, yes/no questions about a photo and what a photo costs, the speed and price comparison |
| 10 | [Hugging Face](10_hugging_face/10_hugging_face.ipynb) | Running open-source models locally with `transformers`. **Needs a GPU, Colab T4** |

## How to Run

### Option A: Google Colab (recommended)

Click the "Open in Colab" badge at the top of any notebook. In Colab, add your OpenAI key as a Colab secret named `OPENAI_API_KEY` (the key icon in the left sidebar), or paste it in when prompted. Notebooks that need data files fetch them from this repository automatically.

Module 10 (Hugging Face) needs a GPU runtime: in Colab go to **Runtime > Change runtime type > T4 GPU** before running it.

### Option B: Local Python

Requirements: Python 3.10 or newer. The single `requirements.txt` in the course root covers every module except Hugging Face (tested on Python 3.10 to 3.14, September 2026).

```bash
pip install -r requirements.txt
export OPENAI_API_KEY="sk-your-key-here"
jupyter notebook
```

Each notebook's setup cell looks for the key in this order: Colab secrets, the `OPENAI_API_KEY` environment variable, an interactive prompt. Setting the environment variable lets every notebook run headlessly.

Module 10 (Hugging Face) needs a GPU and installs `torch`/`transformers` itself in its first cell, so those packages are deliberately left out of `requirements.txt`; run it on Colab's free T4 GPU rather than locally.

## Notes

- All notebooks are committed with their outputs already executed, so you can read them like a finished tutorial and still re-run every cell yourself.
- Generated audio and image files are gitignored; notebooks embed small previews as outputs. Sample data lives next to each notebook (module 2 keeps it in `data/`).
- Model and API facts (prices, model names, deprecations) were verified against the OpenAI documentation in September 2026 (decision models: October 2026). They age; check [developers.openai.com/api/docs/pricing](https://developers.openai.com/api/docs/pricing) when in doubt.
- This is a companion tutorial repo maintained alongside Robert Barcik's other training material repos.
