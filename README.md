# Ecommerce
# Customer Feedback Analysis and Automated Response
## Imarticus Data Science Internship Assessment (Python Foundations & Generative AI)

---

## Project Overview

This project automates the process of identifying critical customer feedback from an e-commerce review dataset and generates personalized apology emails using a Generative AI model.

The workflow consists of data cleaning, rule-based filtering, complaint keyword analysis, and AI-powered customer response generation.

---

## Objective

The objective of this project is to:

- Clean and preprocess customer review data using Python and Pandas.
- Identify critical customer reviews based on rating.
- Extract the most common complaint keywords.
- Automatically generate personalized apology emails using a Large Language Model (LLM).

---

## Dataset

The dataset is a synthetic e-commerce reviews dataset containing **2400 customer records**.

### Columns

- odr_id
- customer_id
- pro_id
- customer_name
- e-mail
- city
- ord_date
- amount
- rating
- reviews
- del_date

---

## Data Cleaning Performed

The following preprocessing steps were applied:

### 1. Missing Value Handling

- customer_name → Missing values replaced with "Unknown"
- city → Missing values replaced with "Unknown"
- amount → Missing values replaced with the median amount

### 2. Standardization

- Standardized city names using Title Case.
- Converted review text to lowercase.

### 3. Email Cleaning

- Removed unwanted special characters from email addresses.

### 4. Text Cleaning

- Converted text to lowercase.
- Removed special characters.
- Removed extra white spaces.

---

## Rule-Based Logic

No Machine Learning model was used.

Critical reviews were identified using the following rule:

```
rating <= 2
```

These reviews represent customers who experienced poor service or product quality.

---

## Complaint Keyword Analysis

The most common complaint keywords were extracted using Python's **collections.Counter** library.

Examples include:

- broken
- late
- delivery
- rude
- missing
- quality
- wrong
- product

---

## Generative AI

The three most detailed negative reviews were sent to a Generative AI model.

The model was prompted to act as a Customer Support Executive and generate:

- Personalized apology emails
- Professional tone
- Empathetic response
- Resolution-focused message

Supported APIs:

- OpenAI GPT
- Google Gemini

---

## Technologies Used

- Python
- Pandas
- NumPy
- Regular Expressions (re)
- Collections.Counter
- OpenAI API / Google Gemini API
- Jupyter Notebook

---

## Project Workflow

1. Load Dataset
2. Explore Dataset
3. Handle Missing Values
4. Clean Review Text
5. Clean Email Data
6. Standardize City Names
7. Filter Critical Reviews
8. Find Complaint Keywords
9. Select Top 3 Detailed Reviews
10. Generate AI Response Emails

---

## Files Included

```
Assessment.ipynb
README.md
ecommerce_reviews_synthetic_2400.csv
```

---

## Installation

Install the required libraries:

```bash
pip install pandas numpy openai google-generativeai
```

---

## Running the Project

1. Download the dataset.
2. Open the Jupyter Notebook.
3. Replace the API key with your own.

Example:

```python
api_key = "YOUR_API_KEY"
```

4. Run all notebook cells sequentially.

---

## Output

The notebook generates:

- Cleaned dataset
- Missing value summary
- Top complaint keywords
- Critical customer reviews
- Three AI-generated apology emails

---

## Conclusion

This project demonstrates how Python, Pandas, and Generative AI can automate customer feedback analysis and significantly reduce manual effort by identifying critical reviews and generating personalized customer support responses.
