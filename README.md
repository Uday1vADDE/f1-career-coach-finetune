# F1 Career Coach — Fine-tuned LLaMA 3.2 1B

I built this because I got tired of asking ChatGPT about H1B sponsorship and getting the same generic list of big tech companies every time.

As an F1 student actively job hunting in the US, I needed something more specific. So I fine-tuned my own model.

---

## What it does

Answers career questions specifically for F1 international students:
- Which companies actually file H1B petitions and how many
- How to tailor your resume for US job descriptions
- Interview prep that accounts for our visa situation
- What to say when recruiters ask about sponsorship

---

## How I built it

Started with LLaMA 3.2 1B Instruct — Meta's open source model. Used QLoRA to fine-tune it, which means I loaded the model in 4-bit to save memory and only trained a small set of adapter weights on top. The original model weights never changed.

- 205 custom training examples generated and cleaned manually
- Trained on a free Kaggle T4 GPU
- Took about 3 minutes
- Training loss went from 3.4 to 2.29

---

## The difference it made

The original LLaMA told me "3M subsidiary Microsociety acquired by Intel" was a real H1B sponsor.

Mine actually gives useful answers.

---

## How to run it

```python
pip install transformers peft trl datasets bitsandbytes
export HF_TOKEN=your_token_here
```

Then run the notebook in order. Everything is commented.

---

## Model on HuggingFace

[udayvadde/f1-career-coach-lora](https://huggingface.co/udayvadde/f1-career-coach-lora)

---

## What I would improve with more time

- More training examples — 200+ is enough to see results but not enough for production
- Add RAG on top for live H1B filing data from myvisajobs.com
- Experiment with larger base model like LLaMA 3.2 3B

---

Built by an F1 student for F1 students.
