# A support inbox that sorts itself

Six Hugging Face pipelines joined into one product. A message comes in, and out come its language, mood, department, a copy without personal details, and a draft reply.

## Results

**No results yet.** The code has been tested with small stand-in models only. Run the notebook once to fill in the outputs.

## What is inside

- One pipeline rebuilt by hand, to show what the single line hides
- Zero-shot routing compared with a keyword baseline
- Personal details removed *before* anything reaches the text generator
- Hands over to a person when confidence is low

## Run it

```bash
git clone https://github.com/tusharkhanna575/The-AI-Swiss-Army-Knife-One-Line-Solutions-with-Hugging-Face-Pipelines.git
cd The-AI-Swiss-Army-Knife-One-Line-Solutions-with-Hugging-Face-Pipelines
pip install -r requirements.txt
jupyter notebook main.ipynb
```

The first run downloads about 5 GB of models from Hugging Face.

| File | What it is |
|---|---|
| `main.ipynb` | The full project |

## Data

24 support messages written for this project, each labelled with team and mood. All names are invented.

## Limits

24 messages can expose a bad idea but cannot prove a good one. The redactor reduces risk and does not guarantee privacy.

---

Day 11 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).
