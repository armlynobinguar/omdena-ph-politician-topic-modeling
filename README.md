# Natural Language Processing Projects

Topic modeling and sentiment analysis notebooks that look at the issues Philippine presidential, vice-presidential and senatorial candidates were discussing, built with gensim LDA, LDA Mallet and pyLDAvis.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?logo=googlecolab&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)

## About

These notebooks come from NLP work on text about Philippine political candidates. The data paths in the notebooks point to an Omdena Philippines politician dataset on Google Drive (`data_processed_translated.csv`), and the notebooks are labeled "Task 8 - Issues". The goal of the task was to pull out the topics each candidate's text centered on, to show where the candidate stood on public issues. The notebooks were run in Google Colab.

## Repository at a glance

| | |
|---|---|
| Created | November 24, 2021 |
| Last commit | December 12, 2021 |
| Commits | 9 |
| Main language | Jupyter Notebook (Python) |
| License | EPL-2.0 |
| Status | Archived project work, no longer maintained |

## What's inside

| File | What it does |
|---|---|
| `TopicModeling12022021.1.ipynb` | End-to-end pipeline for presidential candidates. It detects each text's language (langdetect), translates non-English text (deep-translator), cleans and lemmatizes the text, builds bigrams and trigrams, and scores sentiment with NLTK VADER. It then trains gensim LDA models per candidate (Antonio Parlade Jr., Ferdinand Marcos Jr., Francisco Moreno Domagoso), tunes the number of topics with coherence scores, and visualizes the results (dominant topic per document, word clouds, word-count distributions, cosine similarity). |
| `VP_Task_8_LDA_Mallet.ipynb` | LDA Mallet topic models for vice-presidential candidates, with a coherence-based search over the number of topics and pyLDAvis visualizations. It also builds a small Streamlit app that shows the pyLDAvis view for a candidate picked from a sidebar, served from Colab through localtunnel. |
| `Topic_Modelling_Senatorial_Candidates_6_7.ipynb` | The same LDA Mallet workflow for senatorial candidates Neri Colmenares and Dick Gordon, ending with pyLDAvis and Streamlit HTML output. |
| `Sentiment Analysis Using Topic Modelling in Identifying Leni Robredo's Stand on Philippine Issues and Campaign Rallyb.ipynb` | The LDA Mallet workflow applied to vice-presidential candidate Leni Robredo (dictionary and corpus, optimal topic count, dominant topic per document, pyLDAvis). |
| `NLP` | Plain-text snippet with the package installs, imports and a language-detection helper shared by the notebooks. |
| `LICENSE` | Eclipse Public License 2.0 |

**Notes**

- The input dataset and the trained model pickles were stored on Google Drive and are not part of this repository, so the notebooks cannot be re-run as-is. Many cells keep their saved outputs.
- The LDA Mallet notebooks need the MALLET 2.0.8 Java toolkit and `gensim.models.wrappers.LdaMallet`, which exists only in gensim 3.x (it was removed in gensim 4.0).

## Topics covered

- Text preprocessing: HTML stripping (BeautifulSoup), language detection, machine translation, stopword removal, lemmatization (WordNet), POS tagging, n-grams
- Sentiment scoring with NLTK VADER
- Topic modeling with gensim LDA and LDA Mallet, with the topic count chosen by coherence score
- Topic interpretation: dominant topic per document, most representative sentences, word clouds
- Interactive visualization with pyLDAvis, wrapped in a Streamlit app

## Getting started

1. Open a notebook in Google Colab (the notebooks mount Google Drive and use Colab paths).
2. Install the dependencies used in the notebooks: `pandas`, `numpy`, `nltk`, `gensim` (3.x for Mallet), `pyLDAvis`, `wordcloud`, `matplotlib`, `seaborn`, `scikit-learn`, `beautifulsoup4`, `langdetect`, `deep-translator`, `tqdm` and `streamlit`.
3. For the Mallet notebooks, download MALLET 2.0.8 and set `mallet_path` to its `bin/mallet` executable.
4. Point `text_path` at your own copy of a candidate text dataset with `candidate` and text columns.

## Commit history

- **Nov 24, 2021:** Repository created with a license and a title-only README.
- **Dec 7, 2021:** Added the shared `NLP` snippet, the presidential topic-modeling notebook, the vice-presidential LDA Mallet notebook and the senatorial candidates notebook.
- **Dec 12, 2021:** Added the Leni Robredo topic-modeling notebook.

## Author

Armielyn Obinguar ([@armlynobinguar](https://github.com/armlynobinguar))
