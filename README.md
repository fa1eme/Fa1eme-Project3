# Fa1eme_project3

Named Entity Recognition (NER)

This project is designed for labeling textual information based on various categories. The aim of this project is to identify and classify named entities in input texts. The categories include entities such as person names, organizations, locations, events, and time or date expressions. This project can be used in various fields, including Natural Language Processing (NLP) and information extraction.

In this project, input texts are processed and labeled into the following categories:

- Person Name: Identifying individual names, titles, and associated honors or prefixes.

  Examples: "Barack Obama", "Mr. Mohammadi"

- Organization Name: Identifying names of companies, institutions, ministries, sports clubs, and other organizations.

  Examples: "Microsoft", "Ministry of Health"

- Location Name: Identifying geographical locations, including countries, cities, rivers, mountains, and other physical locations.

  Examples: "Tehran", "Caspian Sea"

- Event Name or Phrase: Identifying significant events such as wars, accidents, elections, fires, and other notable occurrences.

  Examples: "World War II", "2020 U.S. Presidential Election"

- Time or Date Expression: Identifying specific times, dates, and time periods.

  Examples: "Yesterday", "June 2020"

This project uses advanced Natural Language Processing (NLP) techniques and machine learning algorithms to accurately identify entities. With this project, textual information can be easily analyzed and organized, making it valuable for applications such as information extraction, question answering systems, data mining, and search engines.
## Features

This project utilizes the Persian Named Entity Recognition (NER) dataset from the following GitHub repository: [Persian-NER Dataset](https://github.com/Text-Mining/Persian-NER)


Key features of this project include:

1. Named Entity Classification: Identifying and classifying named entities in Persian text into predefined categories such as person names, organization names, location names, and more.

2. Advanced NLP Techniques: The project applies modern Natural Language Processing (NLP) methods and Machine Learning algorithms to effectively recognize and categorize named entities.

3. Evaluation Metrics: The model is evaluated based on key performance metrics such as Precision, Recall, F1-Score, and Accuracy, to ensure high-quality entity recognition.
## Installation

To run this project, you need Python 3.8+ and the following libraries:


```bash
pip install -U transformers
pip install seqeval
pip install evaluate
pip install accelerate
pip install datasets
```
## Usage

After installing the required dependencies, simply run the main script to start the Persian Question Answering system. The script will handle training, evaluation, and computing performance metrics automatically.


```bash
python main.py
```
## Results


In this project, we evaluated the performance of several models for **Named Entity Recognition (NER)**. Below are the evaluation metrics for each model:

| Model                                          | Precision | Recall   | F1-Score | Accuracy |
|------------------------------------------------|----------|----------|----------|----------|
| **HooshvareLab/bert-base-parsbert-uncased**    | 0.7182   | 0.728    | 0.723    | 0.9438   |
| **distilbert-base-multilingual-cased**         | 0.687    | 0.7212   | 0.7037   | 0.9282   |
| **microsoft/mdeberta-v3-base**                | 0.7856   | 0.8166   | 0.8008   | 0.9613   |
| **ParsBERT → BiLSTM → Linear → CRF(1)**       | 0.7829   | 0.7816   | 0.7822   | 0.9580   |
