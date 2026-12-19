**What if an AI could understand the intention behind a patient's words, rather than simply respond to them? 🤔**

# Healthcare AI Chatbot 👩‍⚕️🤖

*Exploring the intersection of Natural Language Processing, Transformer architectures, and digital healthcare.*

A healthcare-focused conversational AI prototype that explores how different language models interpret questions, extract information, and generate responses. The project combines intent-based matching with pretrained BERT, GPT-2, and T5 models to investigate alternative approaches to human–AI interaction.

## My Role & Technical Contributions

**Alaa Eshfaq Shuftai — Data Science | Collaborative Academic Project**

As a contributor to this team project at Umm Al-Qura University, I participated in the development and evaluation of the chatbot across the following areas:

- **Dataset engineering:** Preparing a structured JSON dataset of healthcare-related intents, example requests, and predefined responses.
- **Natural language processing:** Implementing text normalization, punctuation removal, whitespace cleaning, and model-specific tokenization.
- **Intent-based matching:** Developing rule-based response selection using regular expressions and substring matching.
- **Transformer implementation:** Integrating pretrained BERT, GPT-2, and T5 models for extractive question answering and text generation.
- **Prompt engineering:** Structuring patient–assistant prompts and question–context inputs for language model inference.
- **Chatbot development:** Building interactive conversational loops and fallback response mechanisms.
- **Model evaluation:** Exploring BLEU-based response comparison and analyzing the differences between extractive and generative approaches.
- **Research and documentation:** Contributing to the technical methodology, comparative analysis, and academic project report.

## The Challenge Behind the Conversation

A healthcare question can be expressed in many ways. Recognizing familiar requests is relatively straightforward, but responding to unfamiliar wording requires a different approach. This project investigates how predefined responses and pretrained language models can complement one another within a conversational prototype.

## From Raw Text to a Response

```mermaid
flowchart TD
    A[User question] --> B[Text normalization]
    B --> C{Matching dataset request?}
    C -->|Yes| D[Select predefined response]
    C -->|No| E[Configured response mode]
    E --> F[BERT: extract answer]
    E --> G[GPT-2: generate text]
    E --> H[T5: question and context]
    E --> I[Dataset-only fallback]
    F --> J[Display response]
    G --> J
    H --> J
    I --> J
    D --> J
```

The diagram summarizes the response paths explored across the notebook's experiments, rather than a single deployed service.

## Three Transformers, Three Approaches

| Model | Approach | Implementation |
| --- | --- | --- |
| BERT | Extractive question answering | Identifies an answer span within a supplied context using start and end logits. |
| GPT-2 | Autoregressive generation | Generates a continuation from a patient–assistant prompt, with repeated n-gram restriction. |
| T5 | Text-to-text generation | Receives a question and context as a formatted input and generates an answer. |

The models are loaded from pretrained checkpoints using Hugging Face Transformers. The notebook explores inference and integration; it does not implement healthcare-specific fine-tuning.

## Inside the Dataset

The included `data.json` organizes conversational examples into intent categories. Each entry contains an intent title, example requests, and candidate responses; some entries also include context labels.

Topics include greetings, blood pressure inquiries, adverse drug reactions, hospital and pharmacy searches, disease information, and preventive health questions. These are conversational examples, not connected medical records or a clinically validated knowledge base. Context labels do not constitute implemented multi-turn state management.

## Evaluating Language Beyond Accuracy

The notebook includes sample question–reference pairs and uses NLTK sentence-level BLEU to explore lexical overlap between chatbot responses and expected answers. Interactive tests also demonstrate the different response modes.

BLEU is a limited proxy for response similarity, not a measure of medical correctness or semantic understanding. The supplied evaluation calls select dataset mode, and dataset matches can bypass transformer inference. Consequently, the current evaluation does not establish an independent benchmark of the three models.

## Technology Stack

| Area | Tools |
| --- | --- |
| Programming | Python |
| NLP | NLTK, regular expressions |
| Deep learning inference | PyTorch, Hugging Face Transformers |
| Language models | BERT, GPT-2, T5 |
| Data representation | JSON |
| Development | Jupyter Notebook / Google Colab |
| Evaluation | NLTK BLEU |

## Explore the Repository

- [`Yet_another_copy_of_model_2.ipynb`](Yet_another_copy_of_model_2.ipynb) — preprocessing, model integration, interactive chatbot experiments, and evaluation code.
- [`data.json`](data.json) — structured conversational intent dataset.
- [`DM Report.pdf`](DM%20Report.pdf) — collaborative academic research report.

## Getting Started

Keep the notebook and `data.json` in the same working directory. Open the notebook in Jupyter or Google Colab and install the required packages if they are not already available:

```bash
pip install torch transformers nltk sentencepiece numpy keras tensorflow
```

Run the relevant setup, dataset, and model cells before starting an interactive chat experiment. The notebook downloads NLTK resources and pretrained model weights, so internet access is required for initial setup. Type `exit` or `quit` to leave an interactive session.

The notebook contains repeated experimental definitions and separate chat loops; run the cells for the desired experiment in order. Dependencies are not version-pinned, and a fresh end-to-end execution has not been verified for this README.

## Beyond the Prototype

Future development could focus on healthcare-specific fine-tuning, clinically reviewed retrieval sources, independent model evaluation, improved intent recognition, and explicit conversation-state management. A production healthcare system would also require privacy safeguards, clinical validation, and robust safety testing.

**Responsible AI note:** This is an educational research prototype, not a medical device or clinical decision-support system. Its responses may be inaccurate or unrelated to the question. It does not access patient records, hospital systems, or pharmacy databases and must not be used for diagnosis, treatment, or emergency guidance.

## Academic Context

Developed collaboratively at Umm Al-Qura University by Amal Awadh Alotaibi, Alaa Eshfaq Shuftai, Reem Ahmad Alasiri, Ayah Bakur Alhawsawi, and Faten Matouq Almowallad. The individual contributions above describe Alaa's participation in the shared project, not sole authorship.
