# Data Extraction & NLP-Based Text Analysis

**A Python project that extracts article content from web URLs and calculates sentiment, readability, and text-based metrics.**

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Data%20Analysis-Pandas-150458?logo=pandas)](https://pandas.pydata.org/)
[![NLTK](https://img.shields.io/badge/NLP-NLTK-green)](https://www.nltk.org/)
[![BeautifulSoup](https://img.shields.io/badge/Web%20Scraping-BeautifulSoup-yellow)](https://www.crummy.com/software/BeautifulSoup/)

## Overview

This project automates the extraction and analysis of text from a collection of online articles. It uses Python to retrieve article titles and text from URLs, save the extracted content, and calculate a set of sentiment and readability metrics.

The analysis combines dictionary-based sentiment scoring with text-processing techniques to produce structured, article-level results.

## Objectives

- Extract article titles and textual content from a list of URLs.
- Save extracted article content as individual text files.
- Clean and tokenize text for analysis.
- Calculate positive, negative, polarity, and subjectivity scores.
- Measure readability and word-level characteristics.
- Export the calculated metrics into a structured spreadsheet.

## Project Workflow

### 1. Article extraction

- Read article identifiers and URLs from an input spreadsheet (`Input.xlsx`).
- Send HTTP requests using `requests`.
- Parse HTML content with BeautifulSoup.
- Extract the page heading and paragraph text.
- Save each article as a UTF-8 text file named using its `URL_ID`.

### 2. Text preprocessing

- Tokenize text into words and sentences using NLTK.
- Remove English stop words.
- Prepare cleaned tokens for dictionary-based sentiment analysis.

### 3. Sentiment analysis

The project loads positive and negative word lists from the `MasterDictionary` directory and calculates:

| Metric | Description |
|---|---|
| Positive Score | Count of words matched in the positive dictionary. |
| Negative Score | Count of words matched in the negative dictionary. |
| Polarity Score | Indicates the overall positive or negative orientation of the text. |
| Subjectivity Score | Estimates the proportion of sentiment-bearing words in the cleaned text. |

The polarity calculation follows:

```text
(Positive Score - Negative Score)
---------------------------------
(Positive Score + Negative Score) + 0.000001
```

### 4. Readability and text statistics

The notebook also calculates:

- Average sentence length
- Percentage of complex words
- Fog Index
- Complex word count
- Word count
- Average syllables per word
- Personal pronoun count
- Average word length

Syllable counts are obtained using the `textstat` library.

### 5. Output generation

The calculated metrics are combined with each article's `URL_ID` and URL and exported as an Excel file named `Output Data Structure.xlsx`.

A previously generated result file, `final_output.xlsx.csv`, is also included in the repository.

## Technology Stack

| Tool / Library | Use |
|---|---|
| Python | Core programming language |
| Pandas | Spreadsheet handling and tabular data |
| Requests | Fetching article web pages |
| BeautifulSoup | Parsing HTML and extracting article text |
| NLTK | Tokenization and stop-word removal |
| Textstat | Syllable and readability-related calculations |
| Regular Expressions | Personal pronoun matching |
| Google Colab / Jupyter | Notebook execution environment |

## Repository Structure

```text
Data-Extraction-and-NLP/
├── README.md
├── Data_extraction.ipynb
├── Instructions Documentation.pdf
├── Objective.pdf
├── Text Analysis.pdf
├── final_output.xlsx.csv
└── MasterDictionary/
    ├── positive-words.txt
    └── negative-words.txt
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/21f3003095/Data-Extraction-and-NLP.git
cd Data-Extraction-and-NLP
```

### 2. Install dependencies

```bash
pip install pandas requests beautifulsoup4 nltk textstat openpyxl
```

### 3. Prepare the input

The notebook expects an `Input.xlsx` file containing at least these columns:

- `URL_ID`
- `URL`

Place this input file in the notebook's working directory. It is an input to the workflow and is not currently included in the repository.

### 4. Run the notebook

Open `Data_extraction.ipynb` in Jupyter Notebook or Google Colab and run the cells in sequence. The notebook downloads the required NLTK resources and creates article text files before calculating the analysis metrics.

## Project Documentation

- [Project Objective](./Objective.pdf)
- [Instructions Documentation](<./Instructions Documentation.pdf>)
- [Text Analysis Methodology](<./Text Analysis.pdf>)
- [Generated Results (CSV)](./final_output.xlsx.csv)
- [Open the Jupyter Notebook](./Data_extraction.ipynb)

## Notes

- Article extraction depends on the structure and accessibility of each target website. Some sites may block automated requests or use page layouts that require custom parsing.
- The input spreadsheet must be supplied separately before running the complete workflow.
- The notebook is an implementation of the stated text-analysis workflow; metric values should be validated against the project specification before being used for formal decisions.

## Author

**Rishav Sagar** · [GitHub](https://github.com/21f3003095)
