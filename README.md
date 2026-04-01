Cinemania Sentiment Analysis (RNN vs Transformer)
Overview

This project focuses on building and comparing two models for sentiment classification of movie reviews using the IMDB dataset. The goal is to automatically classify reviews as positive or negative.

Two approaches are implemented:

Recurrent Neural Network (RNN)
Transformer (DistilBERT)
Dataset

The IMDB movie reviews dataset is used.
A balanced subset is created by selecting:

1000 positive reviews
1000 negative reviews

The dataset is shuffled and used for training and evaluation.

Models
1. RNN Model
Embedding layer (128)
RNN layer (hidden size 256)
Fully connected layer
Sigmoid activation

Loss: Binary Cross Entropy
Optimizer: Adam (lr = 0.001)
Epochs: 10

2. Transformer Model
Model: distilbert-base-uncased
Tokenization with padding and truncation (max_length = 256)
Fine-tuned for sequence classification

Epochs: 3

Results
RNN
Test Loss: 0.8886
Test Accuracy: 0.4675
Transformer
Eval Loss: 0.2994
Eval Accuracy: 0.882

The Transformer model significantly outperforms the RNN model.

Predictions on New Reviews

Both models were tested on unseen Uzbek-language reviews.
Due to training on English data, predictions may not fully reflect true sentiment.

Conclusion

The Transformer model achieved much better performance compared to the RNN model in terms of both loss and accuracy. It is more suitable for sentiment analysis tasks on textual data. However, for non-English inputs, a multilingual or language-specific model would be more appropriate.
