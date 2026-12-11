# MNIST Random Forest

A random forest that looks at handwritten digits (0 to 9) and guesses which digit each one is. It uses the MNIST dataset: 70,000 images, each 28x28 pixels. It gets 96.78% right on the 17,500 images held back for testing.

I made this after watching [3Blue1Brown's neural network videos](https://www.youtube.com/watch?v=aircAruvnKk), which use MNIST as their example. I wanted to see how close a classical model could get.

## How to run it

1. Install the packages: `pip install scikit-learn pandas matplotlib jupyter`
2. Open the notebook: `jupyter notebook MNIST-RandomForest.ipynb`
3. Run all the cells. The first run downloads the dataset, and training takes a minute or two.

At the end it prints the accuracy and shows a few digits it got wrong.
