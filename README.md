# Similar Courses at ICMC-USP

Which undergraduate courses of ICMC-USP cover similar content? The project collects syllabi, curricula, and requisites from JúpiterWeb, the academic system of the University of São Paulo, merges equivalent courses, and compares their texts.

[![Map of the courses grouped by the topics of their syllabi](viz/app.png)](https://gcarbs1.github.io/study-icmc/)

**[Open the app](https://gcarbs1.github.io/study-icmc/)** (in Portuguese).

- **Courses.** 636 collected records become 528 unique courses after merging codes with the same name or the same text.
- **Topics.** `gemini-embedding-001` embeddings and BERTopic (UMAP + HDBSCAN) group the courses into 26 topics, shown as a neighbour map and word clouds.
- **Similarity.** The cosine between embeddings ranks the courses closest to a course of interest.
- **Programs.** The curricula of 12 programs are shown with their requisites and the workload by topic.

Course project of SCC5836 Visualização Computacional (ICMC-USP, 2026/2) by Gabriel Carbinatto, Enzo Castelo Branco Biondi, and Matheus Rodrigues Ferreira.

## Notebooks

| notebook | content |
|---|---|
| [`00-data_collection`](notebooks/00-data_collection.ipynb) | catalogue, curricula, course pages, and requisites |
| [`01-data_processing`](notebooks/01-data_processing.ipynb) | text normalisation and merging of equivalent courses |
| [`02-methodology`](notebooks/02-methodology.ipynb) | embeddings, topics, similarity, and the data of the app |

`data/raw/` holds the collected pages and tables, `data/processed/` the results, and `index.html` with `html/` the static D3.js app.

## Running

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Run the notebooks in order. The collected pages and the embeddings are cached, so no API key is needed. To compute the embeddings again, copy `.env.example` to `.env`, fill in `GEMINI_API_KEY`, and set `REFRESH_EMBEDDINGS = True`.

To open the app locally:

```bash
python3 -m http.server 8000
```
