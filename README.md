# Natural Language Processing (MBDS Part-Time)

This repository contains the notebooks for the part-time edition of the course. The live sessions introduce the ideas; the discussion forums that follow each live session are where you work with this code.

The notebooks are not a sequence of fill-in-the-blank exercises. Each one starts from a concrete question, changes one thing at a time and finishes by testing where the method breaks. The code runs as it is. In the forums you will change it: your own sentences, your own documents, your own labels, your own thresholds. That is where the learning happens.

## How the course is organised

Each forum session runs from Monday to Thursday. Every day I post one task in the forum and you answer it the same day.

| Session | Format | Topic | Notebooks |
| --- | --- | --- | --- |
| 1 | Live online | Introduction | |
| 2 | Discussion forum | NLP in your own context | Research and discussion, no code |
| 3 | Live online | Linguistic structure and interpretability | |
| 4 | Discussion forum | Parsing and attention in practice | [Dependency parsing](03_linguistic_structure_and_interpretability/dependency_parsing.ipynb), [Attention](03_linguistic_structure_and_interpretability/attention.ipynb) |
| 5 | Live online | Language modelling: encoders and decoders | |
| 6 | Discussion forum | Next-token prediction, decoding and prompting | [Next-token prediction](05_language_modeling/language_modeling.ipynb) |
| 7 | Live online | Transfer learning and fine-tuning | |
| 8 | Discussion forum | Building a text classifier | [Fine-tuning a classifier](06_transfer_learning_and_fine_tuning/transfer_learning_and_fine_tuning.ipynb) |
| 9 | Live online | RAG: the retriever | |
| 10 | Discussion forum | Building and evaluating retrieval | [Sentence embeddings](04_semantics/sentence_embeddings.ipynb) (optional primer), [Sparse and dense retrieval](07_rag/information_retrieval.ipynb) |
| 11 | Live online | RAG: the generator | |
| 12 | Discussion forum | Question answering and RAG end to end | [Extractive QA](07_rag/question_answering.ipynb), [RAG step by step](07_rag/rag_step_by_step.ipynb) |

## Notebook map

| Notebook | Main question |
| --- | --- |
| [Dependency parsing](03_linguistic_structure_and_interpretability/dependency_parsing.ipynb) | What does a dependency parser recover, and how stable is the analysis? |
| [Attention](03_linguistic_structure_and_interpretability/attention.ipynb) | What changes inside a transformer when context changes? |
| [Sentence embeddings](04_semantics/sentence_embeddings.ipynb) | When does semantic similarity help, and what can it fail to distinguish? |
| [Next-token prediction](05_language_modeling/language_modeling.ipynb) | How do local token probabilities become generated text? |
| [Fine-tuning a classifier](06_transfer_learning_and_fine_tuning/transfer_learning_and_fine_tuning.ipynb) | Does a fine-tuned transformer beat a strong lexical baseline? |
| [Sparse and dense retrieval](07_rag/information_retrieval.ipynb) | How do lexical and semantic retrieval fail differently? |
| [Extractive QA](07_rag/question_answering.ipynb) | What happens when the answer is absent or the context is wrong? |
| [RAG step by step](07_rag/rag_step_by_step.ipynb) | Which part of a RAG answer came from retrieval and which part came from generation? |

The sentence-embeddings notebook has no live session of its own. It is a short primer: it picks up the passive-voice failure from the parsing notebook and introduces the vectors that dense retrieval uses. Run it before the retrieval forum if embeddings are new to you.

The three retrieval notebooks are meant to run in order: retrieval first, then reader behaviour, then the complete RAG pipeline.

## Running the notebooks

Each notebook has an **Open in Colab** button at the top and installs its own dependencies with pinned versions. The free Colab tier is enough.

Select a GPU runtime (*Runtime → Change runtime type → GPU*) for the fine-tuning notebook. DistilBERT fine-tuning also runs on CPU, but its three training epochs take much longer. The other notebooks run comfortably on CPU.

If you save a modified copy, use *File → Save a copy in Drive* so your changes do not disappear when the runtime resets.

## Using AI in this course

You are encouraged to use generative AI to research, to write and debug code and to understand error messages. The forums are designed with that in mind: what they ask from you is what an AI assistant cannot produce on your behalf. That means the examples you choose, the outputs you obtained when you ran the code, the decisions you make and the reasons behind them.

Check every AI output you use, and acknowledge it at the end of each forum post, as described in the syllabus. One line is enough, for example: *AI use: ChatGPT to write the hybrid-search function and to explain a shape error; the test cases and the analysis are mine.*

Never paste confidential company data into an AI tool or into the forum. Anonymised or realistic invented examples are fine.

## Data

The disaster-tweet files used in the transfer-learning practice come from Kaggle's [Natural Language Processing with Disaster Tweets](https://www.kaggle.com/competitions/nlp-getting-started) competition and remain subject to its competition rules.

## Previous edition

The practices used in the previous part-time edition are archived under the git tag [`mbds-pt-2025`](https://github.com/acastellanos-ie/NLP-MBD-EN-PT/tree/mbds-pt-2025).
