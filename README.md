# Sentiment-Analysis-with-Python


## Introduction

Sentiment Analysis is a Natural Language Processing (NLP) technique used to determine whether a piece of text expresses a positive, negative, or neutral opinion. It is widely used in social media monitoring, customer feedback analysis, and product reviews.

This project demonstrates a simple sentiment analysis tool built with Python.

## Features

* Analyze text sentiment
* Classify text as Positive, Negative, or Neutral
* Beginner-friendly implementation
* Fast execution

## Source Code

```python
positive_words = {
    "good", "great", "excellent",
    "amazing", "happy", "love"
}

negative_words = {
    "bad", "terrible", "awful",
    "hate", "poor", "sad"
}

def analyze_sentiment(text):
    words = text.lower().split()

    positive_score = sum(
        1 for word in words
        if word in positive_words
    )

    negative_score = sum(
        1 for word in words
        if word in negative_words
    )

    if positive_score > negative_score:
        return "Positive 😊"
    elif negative_score > positive_score:
        return "Negative 😞"
    else:
        return "Neutral 😐"

text = input("Enter a sentence: ")
result = analyze_sentiment(text)

print("Sentiment:", result)
```

## Example Output

```text
Enter a sentence:
I love this amazing project

Sentiment: Positive 😊
```

## Applications

* Product review analysis
* Social media monitoring
* Customer feedback processing
* Chatbots
* Market research

## Future Improvements

* Use machine learning models
* Support multiple languages
* Create a web interface
* Visualize sentiment statistics

## License

MIT License
