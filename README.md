# Tesla Workplace Discussions · YouTube Sentiment Analysis

A notebook study of public YouTube comments about Tesla workplace topics. It collects and filters comments, assigns heuristic sentiment labels, compares text classifiers and uses topic modelling to explore recurring themes.

## Methodology

| Step | Implementation |
| --- | --- |
| Collect | YouTube Data API v3 queries for workplace-related videos and comments |
| Curate | Relevance keywords and minimum comment length |
| Label | VADER and TextBlob rules for positive, neutral and negative pseudo-labels |
| Model | Unigram, bigram, trigram and TF-IDF features with Naive Bayes, logistic regression, linear SVM and random forest |
| Explore | Sentiment plots, frequent terms and LDA topics by sentiment group |

The notebook records **9,795** collected comments and **3,299** after filtering and label assignment. VADER and TextBlob agreed on **57.5%** in the recorded labelling step. The saved linear SVM test output reports **64.70% accuracy** and **0.5864 weighted F1** on 660 pseudo-labelled examples, with **zero neutral-class recall**. Five-fold weighted F1 is about **0.580** in the saved execution output. These figures measure agreement with the heuristic labels under the historical split.

## Explore the analysis

Open the [Jupyter notebook](CW1-Group15-ATA%20-%20Copy.ipynb) for saved plots, model outputs, task distribution and references. A fresh run needs the environment in [requirements.txt](requirements.txt), a YouTube Data API credential supplied locally and a fresh collection or equivalent authorised input. Collection writes CSVs used by later cells. API availability, quota and changing comments affect reproducibility.

The authorship and employment of commenters are unverified. The sampled discussions cannot represent Tesla employees or the workforce as a whole. Topic labels are exploratory interpretations, and sentiment error is especially important for neutral comments.
