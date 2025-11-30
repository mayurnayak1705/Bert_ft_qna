🚀 Built & Deployed a Fine-Tuned BERT QnA Model on GCP
I recently fine-tuned google-bert/bert-base-uncased (110M parameters) on the SQuAD v2 dataset to build a Question-Answering application.
 The model is trained on context → question → answer pairs and is deployed as a lightweight, fast API on Google Cloud Run.

🔗 Try the App: https://lnkd.in/gyy6e6pQ
 Just paste any paragraph and ask questions about it — the model answers strictly from the provided context.

🧠 How is this different from models like ChatGPT?
While ChatGPT and other large LLMs are extremely powerful, they are designed for open-ended generation and may sometimes introduce details not present in the input — commonly called hallucinations.
 This becomes risky in high-stakes domains like:
⚖️ Law
🏥 Healthcare
📊 Compliance
📚 Academic research
A fine-tuned BERT QnA model, on the other hand:
✔️ Reads only the provided context
 ✔️ Extracts answers directly from that text
 ✔️ Does not hallucinate or invent information
 ✔️ Ensures faithfulness and precision
That’s why extractive models like this still play a crucial role despite the rise of large generative models.


HF Model: heisenberg-goddamnright/bert-qa-csv-model
