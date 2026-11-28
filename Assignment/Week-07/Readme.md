Week 7 – Next Token Probability Analysis using GPT-2

Aim:
To inspect next-token probabilities by analyzing logits and top-k candidates using a small open-source language model with Hugging Face Transformers.

Objective:
-Load the GPT-2 language model.
-Tokenize the given input prompts.
-Extract logits for the next token.
-Convert logits into probabilities using Softmax.
-Identify the Top-5 next-token candidates.
-Save the results into a CSV file.

Technologies Used:
-Python
-PyTorch
-Hugging Face Transformers
-GPT-2 Model

pratical Structure:
```text
Week-07/
│
├── main.py
├── requirements.txt
├── README.md
└── week7_probability_results.csv
```

Installation:

Install the required packages:

```bash
python -m pip install -r requirements.txt
```

Execution:

Run the Python program:

```bash
python main.py
```

Input Prompts:
1.The cat is
2.Artificial intelligence is
3.India is a
4.Machine learning helps

Implementation:
1.Load the GPT-2 tokenizer and model.
2.Convert input prompts into token IDs.
3.Obtain model logits.
4.Apply Softmax to calculate probabilities.
5.Extract the Top-5 predicted tokens using torch.topk().
6.Display the candidate tokens and probabilities.
7.Store the results in a CSV file.

Output:
The program displays the Top-5 next-token candidates and their probabilities for each input prompt.

The results are automatically saved in:
week7_probability_results.csv

Result:
Successfully implemented next-token probability analysis using GPT-2 and Hugging Face Transformers. The program generated Top-5 token predictions and saved the results in a CSV file.