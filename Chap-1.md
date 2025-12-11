# Understanding LLMs

## What's LLM
- next-word prediction 
- transformer: pay selective attention to different parts of input

Deep learning: nns with 3 or more layers, no maunal feature extraction 

Machine learning: maunal feature extraction 

### Custom-built LLMs
can 
- outperform general-purpose LLM
- data privacy
- deployment on custom devices 

## Stages of building LLM 
1. Pretraining 
- train on a large, raw(without lablel) data
- result: board understanding of language, text completion, few shot capabilities
2. Fine-Tuning
- train on narrower/specific dataset

- instruction fine-tuning: dataset has instruction and answers
- classification fine-tuning: dataset has texts and associated class labels

## Transformer Intro

### Simplified Transformer
Preprocessed input -> encoder -> embeddings 

Preprocessed partial output + embeddings -> decoder -> next word

### Self-Attention 
 - allows the model to weigh importance of words 
- in Encoder/Decoder layers

### BERT
- Encoder only
- masked word prediction 
- Bidirectional attention

### GPT
- Decoder only 
- aimed for text generation
- but capable of translation although not explicitly taught
- unidirectional attention 
- autoregressive model: incorperate previous outputs as inputs

## Plan 
Stage 1: data preprocessing, LLM architecture(attention mechanism)

Stage 2: pretrain, evaluate 

Stage 3: fine tune



