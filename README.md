# Tracing Common Ground in Human-AI Co-Writing

This repository contains exploratory analysis code for studying noun-phrase level common ground in CoAuthor writing sessions.

## Contents

- `data_analysis.ipynb` - main analysis notebook.
- `CoAuthor - Metadata & Survey - Metadata (creative).csv` and `CoAuthor - Metadata & Survey - Metadata (argumentative).csv` - small metadata files used by the notebook.
- `all_noun.pdf`, `final_noun.pdf`, `noun_phrase_lifecycle.pdf` - exported analysis figures.

## Data

The raw CoAuthor event logs are not committed because they are large. Place the dataset directory at:

```text
coauthor-v1.0/
```

The notebook expects each session log as a JSONL file under that directory.

The local `coauthor-interface/` folder is not committed because it is a separate nested repository and is not required for the notebook analysis.

## Environment

The notebook uses Python with pandas and spaCy. It expects the spaCy English model:

```bash
python -m spacy download en_core_web_sm
```

The word cloud and Sankey visualizations are rendered as inline SVG, so they do not require plotly, matplotlib, or wordcloud.
