![Query-Centric PageRank: follow links, favor the query. 2.1× boost for the best query match.](docs/images/hero-banner.png)

# 🔗 Query-Centric PageRank

![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Information Retrieval](https://img.shields.io/badge/Information-Retrieval-0E7A86?style=for-the-badge)

> **Follow links. Favor the query.** 🔎

Standard PageRank gives a page the same score whatever you search for. This version also looks at how often your query appears in each page, so relevant pages score higher. It is written in plain Python and explained step by step in one notebook.

| 📄&nbsp;Pages | 🔗&nbsp;Links | 🔎&nbsp;Query&nbsp;occurrences | 🎯&nbsp;Damping | 🔁&nbsp;Iterations | 🚀&nbsp;Best&nbsp;match&nbsp;boost |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **6** | **10** | **12** | **0.85** | **27** | **2.1×** |

---

## ✨ Key Features

- 🎯 **Query-aware jumps**: random jumps land more often on pages that contain the query.
- 🕳️ **Dead ends handled**: page 2 has no outgoing links, so its score is shared using the query.
- 🔁 **Stops on its own**: updates end once the total change drops below `0.000001`.
- 🐍 **No libraries needed**: the algorithm uses only built-in Python.

## 🗺️ The Example

![Six pages and their links. The query appears 1, 5, 2, 1, 3 and 0 times in pages 1 to 6.](docs/images/graph.png)

## ⚙️ How It Works

| Step | What happens |
| :---: | :--- |
| 1️⃣ | Divide each page's query count by the total to get its query probability `q(p)` |
| 2️⃣ | Start every page with the same score, `1/6` |
| 3️⃣ | Share each page's score between its outgoing links, and jump using `q(p)` |
| 4️⃣ | Repeat step 3 until the scores stop changing |

```text
PR(p) = (1 - d) · q(p)
      + d · sum of PR(i) / outlinks(i)     for each page i linking to p
      + d · q(p) · sum of PR(j)            for each page j with no links
```

## 🏆 Results

![Scores with standard and query-centric PageRank. Page 2 more than doubles, from 0.074 to 0.152.](docs/images/results-banner.png)

| 🏅&nbsp;Rank | Page | 🔎&nbsp;Occurrences | Standard | Query-centric |
| :---: | :---: | :---: | :---: | :---: |
| 1 | **4** | 1 | 0.348703 | **0.303683** |
| 2 | **6** | 0 | 0.268596 | **0.221333** |
| 3 | **5** | 3 | 0.199904 | **0.217100** |
| 4 | **2** | 5 | 0.073680 | **0.152225** |
| 5 | **3** | 2 | 0.057413 | **0.064190** |
| 6 | **1** | 1 | 0.051705 | **0.041470** |

### 🤔 Why isn't page 2 first?

It has the most query occurrences, and its score more than doubles. But pages 4, 5 and 6 link to each other and never link out, so they keep the score that reaches them until a random jump. In this small graph the query changes the scores, but not the order.

---

## 🚀 Getting Started

**Requirements:** Python 3 · Git

### 1️⃣ Clone and install

```bash
git clone https://github.com/ahmadessawii06/Query-Centric-PageRank.git
cd Query-Centric-PageRank
pip install -r requirements.txt
```

### 2️⃣ Open the notebook

```bash
jupyter notebook query_centric_pagerank.ipynb
```

Then choose **Run → Run All Cells**.

### 3️⃣ Try your own query

Change `words` in Step 1 of the notebook, then run all cells again. At least one count must be above zero.

> 💡 Set `words = [1, 1, 1, 1, 1, 1]` to get the **Standard** column above.

## 📁 Project Structure

```text
Query-Centric-PageRank/
├── query_centric_pagerank.ipynb   # Code and explanation
├── docs/images/                   # README images
├── assignment/                    # Original brief
└── requirements.txt               # Jupyter
```

---

Found it useful? Leave a ⭐ [on the repo](https://github.com/ahmadessawii06/Query-Centric-PageRank), or [report a bug or an idea](https://github.com/ahmadessawii06/Query-Centric-PageRank/issues).
