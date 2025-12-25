# Smart Prompt Router (Mini Agent)

## Project
This project implements a mini AI agent that automatically detects the intent of a user prompt and routes it to the appropriate NLP model.

The system can handle:
- Translation
- Summarization
- Sentiment analysis
- Question Answering
- General chat

It mimics how real AI systems route user requests to specialized models.

---

## How it works
1. The user enters a text prompt
2. A text classifier predicts the intent
3. The router selects the corresponding model
4. The selected model processes the input
5. The final response is returned to the user

---

## Models used
- **Intent classification**: DistilBERT (fine-tuned)
- **Translation**: Helsinki-NLP OpusMT
- **Summarization**: T5-small
- **Sentiment analysis**: DistilBERT SST-2
- **Question Answering**: DistilBERT SQuAD
- **Chat**: rule-based responses

---

## How to run
1. Install dependencies:
```bash
pip install -r requirements.txt
