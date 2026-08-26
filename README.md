# MNIST digit classifier — random forest

## What it is

A random forest model that reads handwritten digits (0–9) from the MNIST dataset (70,000 images), each stored as a row of 784 grayscale pixel values. **96.78% accuracy** (16,936/17,500 correct) on held-out validation data, plus a look at the digits it got wrong.

## Why I built it

I was watching the [3Blue1Brown deep learning series](https://www.youtube.com/watch?v=aircAruvnKk) and I realized that I could apply my knowledge of classical machine learning to the digit classification example he was using to explain neural networks. I wanted to test my skills and see how close I could get to the accuracy of a neural network.

## How to run it

Needs Python 3 with `scikit-learn`, `pandas`, and `matplotlib`. Open `MNIST-RandomForest.ipynb` in Jupyter and run all cells. The dataset downloads automatically on first run. Training takes a minute or two.

## What I learned

This project taught me how to persevere through challenges and apply what I learned from Kaggle to a real problem that I was interested in. I also learned how to show images and how to use classifier models and when to apply them because in the past I have only used regressor models. 
