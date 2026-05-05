                                                               NLP Restaurant Reviews Sentiment Analysis with Gradio Interface

A machine learning project designed to classify restaurant reviews as positive or negative. The project includes a full text-processing pipeline and an interactive web interface.


Key Highlights
Custom NLP Preprocessing: To improve model sensitivity, I manually refined the NLTK stopword list by removing the word "not". This ensures the model correctly captures negations which are crucial for sentiment accuracy (e.g., "not bad" vs "bad").


User Interface: Built an interactive dashboard using Gradio, allowing users to test real-time reviews easily.


Clean Code: The logic is implemented using clear conditional structures to ensure maintainability and readability.



Tech Stack
Language: Python

Libraries: Pandas, Scikit-learn, NLTK

Deployment: Gradio




How to Use
Clone the repository.

Install dependencies: pip install -r requirements.txt.

Run the application: python app.py.