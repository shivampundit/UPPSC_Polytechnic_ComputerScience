# Chapter 03: Computer Vision and NLP - MCQs

1. The main goal of computer vision is to:
	a) Understand and interpret visual information
	b) Translate languages
	c) Play games
	d) Store large data
   
	**Answer:** a) Understand and interpret visual information
	**Explanation:** Computer vision focuses on enabling machines to interpret images and videos, extract features, and make decisions based on visual data. Applications include facial recognition, object detection, and autonomous vehicles.

2. Which of the following is an application of Natural Language Processing (NLP)?
	a) Object detection
	b) Sentiment analysis
	c) Image segmentation
	d) Path planning
   
	**Answer:** b) Sentiment analysis
	**Explanation:** Sentiment analysis is a common NLP application, used to determine the emotional tone of text in reviews, social media, and customer feedback. Object detection and image segmentation are computer vision tasks.

3. Optical Character Recognition (OCR) is used to:
	a) Recognize faces in images
	b) Convert images of text into machine-encoded text
	c) Translate spoken language
	d) Detect objects in videos
   
	**Answer:** b) Convert images of text into machine-encoded text
	**Explanation:** OCR extracts text from images or scanned documents, enabling digitization and searchability of printed materials. It is widely used in document management and data entry automation.

4. In NLP, tokenization refers to:
	a) Assigning labels to images
	b) Breaking text into words or phrases
	c) Detecting objects in images
	d) Compressing data
   
	**Answer:** b) Breaking text into words or phrases
	**Explanation:** Tokenization is the process of splitting text into smaller units (tokens), such as words or sentences, which are then analyzed for further processing like parsing or sentiment analysis.

5. Which technique is used for dividing an image into meaningful parts?
	a) Image segmentation
	b) Speech recognition
	c) Named Entity Recognition
	d) Parsing
   
	**Answer:** a) Image segmentation
	**Explanation:** Image segmentation divides an image into regions or segments, each representing a meaningful part, such as separating objects from the background. It is crucial for object detection and medical imaging.

6. Which algorithm is commonly used for object detection in computer vision?
	a) YOLO
	b) Naive Bayes
	c) K-means
	d) Apriori
   
	**Answer:** a) YOLO
	**Explanation:** YOLO (You Only Look Once) is a popular real-time object detection algorithm that can detect multiple objects in images and videos with high speed and accuracy.

7. In NLP, what is Named Entity Recognition (NER) used for?
	a) Identifying objects in images
	b) Detecting entities like names, dates, and locations in text
	c) Translating languages
	d) Compressing data
   
	**Answer:** b) Detecting entities like names, dates, and locations in text
	**Explanation:** NER is an NLP technique used to locate and classify named entities in text, such as people, organizations, locations, and dates, which is essential for information extraction and question answering.

8. Which of the following is a challenge in computer vision?
	a) Variability in lighting and viewpoint
	b) Tokenization
	c) Parsing
	d) Sentiment analysis
   
	**Answer:** a) Variability in lighting and viewpoint
	**Explanation:** Computer vision systems must handle changes in lighting, viewpoint, occlusion, and background clutter, making accurate interpretation of images challenging.

9. A common feature descriptor in classical vision is:
	a) MFCC
	b) SIFT/SURF
	c) BLEU
	d) TF-IDF
   
	**Answer:** b) SIFT/SURF
	**Explanation:** SIFT/SURF are local feature descriptors; MFCC for audio, TF-IDF/ BLEU for NLP.

10. CNNs are effective for vision because they:
	a) Ignore spatial locality
	b) Exploit local receptive fields and weight sharing
	c) Use only fully connected layers
	d) Require no data
   
	**Answer:** b) Exploit local receptive fields and weight sharing
	**Explanation:** Convolutions capture spatial patterns efficiently.

11. In NLP, word embeddings (e.g., Word2Vec) map:
	a) Words to random numbers
	b) Words to dense vectors capturing semantic similarity
	c) Images to labels
	d) Audio to spectrograms
   
	**Answer:** b) Words to dense vectors capturing semantic similarity
	**Explanation:** Embeddings position semantically similar words nearby in vector space.

12. Transformers use:
	a) Recurrence for long-range dependencies
	b) Self-attention to model token relationships
	c) Only CNNs
	d) Hand-crafted rules
   
	**Answer:** b) Self-attention to model token relationships
	**Explanation:** Attention mechanisms replace recurrence for sequence modeling.

13. BLEU score evaluates:
	a) Image classification accuracy
	b) Machine translation quality
	c) Object detection IoU
	d) Speech recognition WER
   
	**Answer:** b) Machine translation quality
	**Explanation:** BLEU compares candidate translations to references using n-gram precision.

14. NER identifies:
	a) On-screen pixels
	b) Named entities (people, places, dates) in text
	c) Audio features
	d) Segmented regions in images
   
	**Answer:** b) Named entities (people, places, dates) in text
	**Explanation:** NER is an information extraction task.

15. Data augmentation in vision helps by:
	a) Reducing dataset size only
	b) Improving generalization via transformations (flip, crop, noise)
	c) Removing labels
	d) Eliminating training
   
	**Answer:** b) Improving generalization via transformations (flip, crop, noise)
	**Explanation:** Augmentation increases variability and reduces overfitting.

16. Tokenization challenges include:
	a) Handling multi-word expressions and languages without clear word boundaries
	b) Measuring disk usage
	c) Video frame rates
	d) GPU memory
   
	**Answer:** a) Handling multi-word expressions and languages without clear word boundaries
	**Explanation:** Chinese/Japanese require segmentation; idioms complicate tokens.

17. IoU (Intersection over Union) measures:
	a) Overlap between predicted and ground truth boxes in detection
	b) BLEU quality
	c) Audio similarity
	d) Cosine similarity of embeddings
   
	**Answer:** a) Overlap between predicted and ground truth boxes in detection
	**Explanation:** IoU quantifies detection quality; higher IoU means better localization.

18. Attention mechanism benefits include:
	a) Fixed-length context only
	b) Dynamic focus on relevant tokens/features
	c) No interpretability
	d) Only speed gains
   
	**Answer:** b) Dynamic focus on relevant tokens/features
	**Explanation:** Attention improves sequence modeling and interpretability.

19. Language models are evaluated with:
	a) Perplexity (lower is better)
	b) MSE
	c) IoU
	d) PSNR
   
	**Answer:** a) Perplexity (lower is better)
	**Explanation:** Perplexity measures how well a model predicts text sequences.

20. OCR pipelines typically include:
	a) Edge detection, segmentation, character recognition, post-processing
	b) Audio filtering only
	c) Face detection
	d) Speech-to-text
   
	**Answer:** a) Edge detection, segmentation, character recognition, post-processing
	**Explanation:** OCR combines vision steps to convert images of text to machine-encoded text.
