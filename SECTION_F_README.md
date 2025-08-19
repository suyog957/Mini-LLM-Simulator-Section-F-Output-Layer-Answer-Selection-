# 🧠 Section F: Output Layer (Answer Selection)

## 🔍 Overview
This section simulates how a Mini-LLM predicts the **answer to a question** from a paragraph using:

- Cosine similarity between question and paragraph embeddings
- Token scoring and span prediction
- Probability distribution visualization

---

## 🧠 Key Concepts

### Cosine Similarity
- Measures similarity between the **context vector** (question) and each token vector (paragraph).
- Higher similarity means a higher likelihood of being the correct answer.

### Output Scoring
- Apply softmax to convert similarity scores into probabilities.
- Predict the token with the highest score as the most likely answer.

---

## 📊 Visualizations

- Cosine similarity scores
- Token probability distribution

---

## ✅ Output
- `predicted_token`: The token in the paragraph that best matches the question.
