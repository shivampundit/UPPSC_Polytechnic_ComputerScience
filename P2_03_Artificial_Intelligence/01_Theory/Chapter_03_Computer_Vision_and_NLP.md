# Chapter 3: Computer Vision and Natural Language Processing

## Computer Vision

Computer vision enables machines to interpret and understand visual information from images and video.

### Vision Pipeline

```
Image Acquisition → Preprocessing → Feature Extraction → Object Recognition → Interpretation
      ↓                  ↓                ↓                    ↓                  ↓
  Camera/sensor    Noise removal,    Edges, corners,     Classification,     Scene
  captures image   enhancement       textures, shapes    detection            understanding
```

### Low-Level Vision (Image Processing)

| Task | Description | Techniques |
|---|---|---|
| **Edge detection** | Find boundaries in images | Sobel, Canny, Laplacian of Gaussian |
| **Noise removal** | Reduce image noise | Gaussian filter, median filter |
| **Segmentation** | Partition image into regions | Thresholding, watershed, region growing |
| **Feature extraction** | Detect distinctive points | SIFT, SURF, ORB, Harris corners |

### Mid-Level Vision

| Task | Description |
|---|---|
| **Stereo vision** | Depth from two camera views (disparity map) |
| **Optical flow** | Motion estimation from consecutive frames |
| **Structure from motion** | 3D reconstruction from 2D image sequences |
| **Texture analysis** | Classification based on surface patterns |

### High-Level Vision (Understanding)

| Task | Techniques | Application |
|---|---|---|
| **Image classification** | CNN (ResNet, VGG, Inception) | "This is a cat" |
| **Object detection** | YOLO, Faster R-CNN, SSD | Bounding boxes around objects |
| **Semantic segmentation** | U-Net, DeepLab | Pixel-level classification |
| **Instance segmentation** | Mask R-CNN | Separate each object instance |
| **Face recognition** | FaceNet, ArcFace | Identity verification |
| **Scene understanding** | Graph neural networks, transformers | "A person riding a bicycle on a street" |

### CNN Architecture for Vision

```
Input Image → [Conv → ReLU → Pool] × N → Flatten → [FC] × M → Output
              ~~~~~~~~~~~~~~~~~~~~         ~~~~~~~~~~~~~~~~
              Feature extraction            Classification

Conv layer: Applies learnable filters (kernels) to detect features
Pool layer: Downsamples (max pooling, average pooling)
FC layer:   Fully connected for final classification
```

---

## Natural Language Processing (NLP)

NLP enables computers to understand, interpret, and generate human language.

### NLP Pipeline

```
Raw Text → Tokenization → POS Tagging → Parsing → Semantic Analysis → Pragmatics
              ↓              ↓            ↓              ↓                ↓
         Split into     Assign word    Build parse   Meaning          Context,
         tokens         categories     tree          extraction       intent
```

### Levels of Language Analysis

| Level | Concern | Example |
|---|---|---|
| **Phonological** | Speech sounds | Speech recognition, text-to-speech |
| **Morphological** | Word structure (prefixes, suffixes, stems) | "unhappiness" → un + happy + ness |
| **Lexical** | Word meaning, vocabulary | Word embeddings, dictionary lookup |
| **Syntactic** | Grammar, sentence structure | Parse trees, dependency parsing |
| **Semantic** | Meaning of sentences | Predicate logic, semantic roles |
| **Discourse** | Multi-sentence meaning | Coreference resolution, coherence |
| **Pragmatic** | Context, intent, world knowledge | "Can you pass the salt?" = request |

### Key NLP Tasks

| Task | Description | Approach |
|---|---|---|
| **Tokenization** | Split text into words/subwords | Whitespace, BPE, WordPiece |
| **POS tagging** | Assign part of speech | HMM, CRF, BiLSTM |
| **Named Entity Recognition** | Identify names, places, dates | CRF, BiLSTM-CRF, Transformers |
| **Parsing** | Analyse grammatical structure | CFG, dependency parser |
| **Machine translation** | Translate between languages | Seq2seq, Transformers, attention |
| **Sentiment analysis** | Determine opinion/emotion | Classification (SVM, BERT) |
| **Question answering** | Answer questions from text | Reading comprehension models |
| **Text generation** | Produce coherent text | Language models (GPT, T5) |
| **Summarization** | Condense text | Extractive or abstractive methods |
| **Speech recognition** | Audio → text | CTC, attention-based, Whisper |

### Parsing in NLP

| Parser Type | Description |
|---|---|
| **Constituency parsing** | Builds phrase-structure tree (NP, VP, S) |
| **Dependency parsing** | Links words by grammatical relations (subject, object) |

**Constituency parse tree** for "The cat sat on the mat":

```
              S
           /     \
         NP       VP
        / \      / \
      Det  N    V    PP
      The cat  sat  / \
                   Prep NP
                   on  / \
                     Det  N
                     the  mat
```

### Word Representations

| Method | Description | Properties |
|---|---|---|
| **One-hot encoding** | Binary vector, single 1 | Sparse, no similarity |
| **TF-IDF** | Term frequency × inverse doc frequency | Captures word importance |
| **Word2Vec** | Dense vector from context prediction (CBOW / Skip-gram) | Captures semantic similarity |
| **GloVe** | Matrix factorization on co-occurrence statistics | Global context |
| **ELMo** | Contextualized embeddings from BiLSTM | Different meaning per context |
| **BERT** | Bidirectional transformer embeddings | State-of-art contextual representations |

### Language Models

| Model | Architecture | Training Objective |
|---|---|---|
| **N-gram** | Count-based | $P(w_n | w_1 ... w_{n-1}) \approx P(w_n | w_{n-k} ... w_{n-1})$ |
| **RNN / LSTM** | Recurrent neural network | Next word prediction |
| **Transformer** | Self-attention mechanism | Masked language model / next token |
| **GPT** | Decoder-only transformer | Left-to-right next token prediction |
| **BERT** | Encoder-only transformer | Masked token prediction + next sentence |
| **T5** | Encoder-decoder transformer | Text-to-text framework |

---

## Vision + NLP Integration

| Task | Input → Output | Example Model |
|---|---|---|
| **Image captioning** | Image → text description | Show-and-Tell, Vision-Transformer + GPT |
| **Visual QA** | Image + question → answer | VQA models, CLIP |
| **Text-to-image** | Text prompt → image | DALL-E, Stable Diffusion |
| **Video understanding** | Video → description/analysis | Video transformers |
