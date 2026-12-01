# Qforia

Qforia predicts the query fan-out behind Google's AI Overviews and AI Mode. You give it one search query. It asks Gemini for the synthetic queries an AI search system would likely run in the background, repeats that several times, and shows which queries keep coming back.

This repository is a fork of [iPullRank-dev/qforia](https://github.com/iPullRank-dev/qforia) (v2). It adds two columns for content planning:

| Column | What it holds |
|---|---|
| **Related FAQ** | The question a searcher would likely ask next after that query |
| **Industry Scope** | The sector or use case the query is most relevant to, in 2-4 words |

Both sit next to the query in the results table, are in every CSV export, and are saved with each run.

## Quick start

You need Python 3.11 or newer and a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/Pacamaraprogress/qforia.git
cd qforia/streamlit
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run qforia.py --server.address localhost
```

The app opens at `http://localhost:8501`. Paste your key in the sidebar, type a query, and press **Run Fan-Out**.

### Giving the app your API key

The app uses the first of these it finds:

1. What you paste in the **Gemini API Key** field in the sidebar.
2. `GEMINI_API_KEY` in `streamlit/.streamlit/secrets.toml` (`secrets.toml` is in `.gitignore`):
   ```toml
   GEMINI_API_KEY = "your-key"
   ```
3. The `GEMINI_API_KEY` (or `GOOGLE_API_KEY`) environment variable.

A key from options 2 or 3 stays on the server. The sidebar field stays empty and only says that a saved key is in use.

Never commit a key. This repository is public.

### Who can open the app

Qforia is built for one person on their own computer. Keep `--server.address localhost` in the run command. Without it, Streamlit listens on your whole network, and anyone on the same Wi-Fi can open the app.

Do not host it for other people as it is. Anyone who can open the app can:

- run fan-outs on your Gemini key, if one is saved in secrets or the environment
- see and export every saved run in the **History** tab
- point the **SQLite DB path** field at other files on the machine

## Using it

Sidebar settings:

| Setting | What it does |
|---|---|
| **Gemini model** | `gemini-3.8-flash` by default. Choose **Custom…** to type any other model id. |
| **Thinking level** | `low`, `medium` or `high`. `model default` sends nothing. |
| **Fallback model** | Used for a pass only when the main model keeps failing. |
| **Input Mode** | One query, or a list with one query per line. |
| **Search Mode** | *AI Overview (simple)* asks for at least 10 queries per pass. *AI Mode (complex)* asks for at least 20. |
| **Fan-out passes per query** | How many times the same prompt runs (1-10, default 5). Each pass is one Gemini request. |
| **Storage** | Where runs are saved, and whether to save them. |
| **Rank lookups (FetchSERP)** | Optional. Checks where a domain ranks for each synthetic query. Needs a FetchSERP key. |

### Reading the results

| Column | Meaning |
|---|---|
| Query | The synthetic query |
| Google | Opens the query in Google Search |
| Related FAQ | Follow-up question. Taken from the first pass that gave one. |
| Industry Scope | Sector or use case. When passes disagree, the most common label wins. |
| Type | Reformulation, related, implicit, comparative, entity expansion or personalized |
| Intent | What the searcher wants |
| Routing format | The content format an AI system would likely prefer (FAQ page, comparison table, how-to steps and so on) |
| Freq | Number of passes that produced this query. Queries match by exact text after lowercasing and stripping punctuation. |
| Weight | Freq divided by successful passes. High weight means a stable part of the fan-out. 1x queries are the long tail. |
| Avg rank | Average position of the query inside each pass's list |

Above the table, the fan-out diagram shows seed → type → queries. Thicker edges mean higher weight.

### Exports

- **Download queries (CSV):** one row per unique query with all columns
- **Download selected:** only the rows you ticked
- **Download raw passes (CSV):** every query from every pass, before merging
- **History tab:** reopen any saved run, or export all saved queries at once

## Models

The model list in `qforia.py` was checked against Google's pages on 1 December 2026.

| Model id | Note |
|---|---|
| `gemini-3.8-flash` | Default. The model upstream v2 was built on. |
| `gemini-4-hydrogen` | Lowest-priced Gemini 4 model |
| `gemini-3.6-flash` | |
| `gemini-3.5-flash-lite` | Cheapest. Also the default fallback. |
| `gemini-3.1-pro-preview` | Preview model |

Google retires model ids often. If a model stops working, check the [deprecations page](https://ai.google.dev/gemini-api/docs/deprecations) and the [models page](https://ai.google.dev/gemini-api/docs/models), then edit `GEMINI_MODELS` near the top of `streamlit/qforia.py` or use **Custom…**. Prices are on the [pricing page](https://ai.google.dev/gemini-api/docs/pricing).

Cost grows with passes: one seed query at 5 passes is 5 Gemini requests. A bulk list of 20 queries at 5 passes is 100.

## Storage

Runs are saved to `streamlit/qforia_runs.sqlite` by default. The app creates that file the first time it opens. All `.sqlite` files are in `.gitignore`, so your saved queries are not committed.

Upstream saves to `streamlit/qforia.sqlite` and keeps that file, with its own runs, in its repository. This fork does not track it and uses a different file name, so merging upstream later cannot replace your history. To save somewhere else, open **Storage** in the sidebar and change **SQLite DB path**.

Databases made before this fork's columns existed still open. The app adds the two columns on first use, and older runs show empty Related FAQ and Industry Scope cells.

## Clustering (off by default)

Upstream ships an optional step that embeds the queries locally with [EmbeddingGemma 2](https://huggingface.co/google/embeddinggemma-2), groups them, and draws a 2-D map. It is switched off because it downloads a model of about 1.5 GB and needs `torch`.

To turn it on, set `CLUSTERING_ENABLED = True` in `streamlit/qforia.py` and uncomment the clustering packages in `streamlit/requirements.txt`.

## Files

| Path | What it is |
|---|---|
| `streamlit/qforia.py` | The app |
| `streamlit/requirements.txt` | Python packages |
| `streamlit/qforia_runs.sqlite` | Your run history. Made on first use, not in the repository. |
| `.devcontainer/` | GitHub Codespaces setup |

## Tested with

Python 3.12, `streamlit` 1.67.0, `google-genai` 3.6.1, `pandas` 3.1.2, `plotly` 7.2.0 (1 December 2026). That check ran the whole app against stand-in Gemini responses, not the live API.

## Keeping the fork current

Changes made in this fork are marked with `Fork addition` comments in `streamlit/qforia.py`. To pull in new upstream work:

```bash
git remote add upstream https://github.com/iPullRank-dev/qforia.git
git fetch upstream
git merge upstream/main
```

If `streamlit/qforia.py` conflicts, keep upstream's version and re-apply the marked additions.

This fork removed four files that upstream still has. Git reports a conflict on any of them that upstream has changed since the last merge:

- `streamlit/qforia.sqlite` is upstream's run history, not yours.
- `streamlit/__pycache__/qforia.cpython-310.pyc` is a compiled copy of upstream's app. Python rebuilds it by itself.
- `streamlit/qforia-single.py` and `streamlit/qforia-fetchserp.py` are upstream's older scripts. They used Gemini model ids that Google has since retired or redirected, and the old `google-generativeai` package. `qforia.py` covers what both did.

Remove each one again with `git rm`, for example `git rm streamlit/qforia.sqlite`.

## Credits

Qforia is made by [iPullRank](https://ipullrank.com/). This fork adds the two columns above, updates the model list, and leaves out upstream's two older scripts.
